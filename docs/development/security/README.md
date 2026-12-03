
# Security

This document describes the authentication, encryption, input-validation, and secrets-handling patterns used in `nats.rs` — the Flamingo-maintained fork of the Rust client libraries for [NATS.io](https://nats.io). The repository publishes four cargo artifacts (`async_nats`, `nats`, `nats_server`, `nats_test_server`) and is consumed as a dependency by [OpenFrame OSS Frontend](https://github.com/flamingo-stack/openframe-oss-frontend) and [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib). Because this is a foundational library rather than a deployed service, "security" here means: how the client authenticates to a NATS server, how it protects credentials in memory, and what guarantees downstream consumers can rely on when they pin `async_nats` or `nats`.

> **Scope note.** The code-graph index for this repository is **partial** — one repository that may depend on this crate is not currently visible to the graph. Treat every public symbol in `async-nats/src/` and `nats/src/` as a cross-repository API surface before renaming or removing it, even if `find_code_consumers` shows no caller today.

## Table of Contents

- [Authentication and Authorization Patterns](#authentication-and-authorization-patterns)
- [Data Encryption and Secure Storage](#data-encryption-and-secure-storage)
- [Input Validation and Sanitization](#input-validation-and-sanitization)
- [Common Security Vulnerabilities and Mitigations](#common-security-vulnerabilities-and-mitigations)
- [Security Testing and Code Review Guidelines](#security-testing-and-code-review-guidelines)
- [Environment Variables and Secrets Management](#environment-variables-and-secrets-management)

---

## Authentication and Authorization Patterns

Both crates support the full range of NATS server authentication mechanisms. Which one applies depends on how the server is configured and which `ConnectOptions`/`Options` builder methods the calling application uses.

### Supported Authentication Mechanisms

| Mechanism | `async_nats` entry point | `nats` entry point |
|---|---|---|
| Username / password | `ConnectOptions::user_and_password` | `nats::Options::with_user_pass` |
| Bearer token | `ConnectOptions::token` | `nats::Options::with_token` |
| NKey (Ed25519 challenge-response) | `ConnectOptions` NKey builder (feature `nkeys`) | `nats::Options::with_nkey` |
| JWT + NKey `.creds` file | `ConnectOptions::with_credentials_file` / `credentials_file` | `nats::Options::with_credentials` |
| mTLS client certificates | `async-nats/src/tls.rs` | `nats::Options::client_cert` + `add_root_certificate` |

The `Auth` struct in `async-nats/src/auth.rs` is the central place that carries credential state through a connection attempt — it holds `jwt`, `nkey`, `signature`, `username`, `password`, and `token` fields, plus an optional `signature_callback` used for NKey challenge signing. This struct derives `Clone` and `Default` only; it does not implement `Debug`, which avoids an accidental `{:?}` print leaking a password or token into logs.

### JWT + NKey `.creds` File Parsing

Both crates parse the standard NATS `.creds` file format (a JWT block followed by an NKey seed block) using a regex defined once as a lazily-initialized static:

- `async-nats/src/auth_utils.rs` — `parse_jwt_and_key_from_creds`, gated behind the `nkeys` feature, uses `std::sync::LazyLock<Regex>` for `USER_CONFIG_RE`.
- `nats/src/auth_utils.rs` — `jwt_kp`, uses `once_cell::sync::Lazy<Regex>` for the same pattern.

This conforms to code rule `NATSRS-009` ("Regex values must be compiled exactly once via a lazy static initializer"): a `Regex::new(...)` inline inside a function body that runs on every connection attempt would recompile the pattern repeatedly and is rejected in review.

```rust
// async-nats/src/auth_utils.rs (illustrative excerpt of the parsing entry point)
#[cfg(feature = "nkeys")]
pub(crate) fn parse_jwt_and_key_from_creds(contents: &str) -> io::Result<(&str, KeyPair)> {
    let jwt = parse_decorated_jwt(contents).ok_or_else(|| {
        io::Error::new(io::ErrorKind::InvalidData, "cannot parse user JWT from the credentials file")
    })?;
    let nkey = parse_decorated_nkey(contents).ok_or_else(|| {
        io::Error::new(io::ErrorKind::InvalidData, "cannot parse nkey from the credentials file")
    })?;
    let kp = KeyPair::from_seed(nkey).map_err(|err| io::Error::new(io::ErrorKind::InvalidData, err))?;
    Ok((jwt, kp))
}
```

Integration coverage for each mechanism lives under `nats/tests/` and `async-nats/tests/`:

- `nats/tests/auth_nkey.rs` — NKey challenge-response signing against `tests/configs/nkey.conf`.
- `nats/tests/auth_tls.rs` — mTLS handshake with root CA and client cert/key pairs, including a scenario where the connection is expected to fail without certificates and another with an IP address that mismatches the certificate's SAN entry.
- `nats/tests/auth_token.rs` — bearer-token auth, including an override scenario where a bad token passed via `Options` is superseded by a valid token embedded in the server URL.
- `nats/tests/auth_user_pass.rs` — username/password auth with the same override pattern.
- `async-nats/tests/jwt_tests.rs` — JWT-based auth via `with_credentials_file` and the builder form `credentials_file`, plus a multi-server reconnect test (`jwt_reconnect`) that kills servers one at a time and confirms the subscription survives.

### The Flamingo-Specific JWT Refresh Callback

The one authentication behavior that is specific to this fork (not present upstream) is `ConnectOptions::auth_url_callback` (`async-nats/src/options.rs`, around line 1227). It lets a connecting client register an async callback that is invoked whenever the server reports an `Authorization Violation`, fetches a fresh JWT from an external auth service (in Flamingo's deployment, the OpenFrame Auth API), and transparently retries the connection with the new token — without the caller's publish/subscribe code observing an error.

```mermaid
sequenceDiagram
    participant App as Application
    participant Client as Client
    participant Connector as Connector
    participant Server as NATS Server
    participant OFAuth as OpenFrame Auth API

    App->>Client: publish or subscribe
    Client->>Connector: forward command
    Connector->>Server: CONNECT with current JWT
    Server-->>Connector: -ERR Authorization Violation
    Connector->>Connector: handle_auth_error
    Connector->>OFAuth: invoke auth_url_callback
    OFAuth-->>Connector: fresh JWT
    Connector->>Connector: update options.auth.jwt
    Connector->>Server: reconnect with new JWT
    Server-->>Connector: plus OK
    Connector-->>Client: connection restored
    Client-->>App: publish or subscribe resumes transparently
```

Because `auth_url_callback` is a public method on `ConnectOptions`, any change to its signature or behavior is a cross-repository change: the code graph lists `OpenFrame OSS Frontend` (`apps/desktop/src-tauri`, unversioned pin) and `OpenFrame OSS Library` (`clients/openframe-client`, pinned to `async_nats` 0.53.1) as direct consumers of the `async_nats` artifact. Treat this symbol — and `Client`, `ConnectOptions` more broadly — as a stable public contract. Confirm with `find_code_consumers` before altering its signature, since coverage is partial and an absent caller today does not prove no one else depends on it.

### Authorization Model

NATS authorization (which subjects a connection may publish/subscribe to) is enforced entirely server-side via account/permission configuration; the client libraries do not implement their own authorization logic. The client's responsibility is limited to presenting the correct credentials during the `CONNECT` handshake and handling the server's `-ERR` responses (including `Authorization Violation`) correctly — which is exactly what `Connector::handle_auth_error` and the retry loop in `async-nats/src/connector.rs` do.

---

## Data Encryption and Secure Storage

### Transport Encryption (TLS)

Both crates support TLS-encrypted connections to the NATS server.

- `async-nats/src/tls.rs` builds the `rustls::ClientConfig` used for TLS connections, including loading root certificates and client certificate/key pairs.
- `nats/src/auth_utils.rs` provides `load_certs` and `load_key`, which parse PEM-encoded client certificates and private keys via `rustls_pemfile`, returning `webpki::types::CertificateDer` / `PrivateKeyDer` values consumed by the TLS handshake.
- `async-nats/tests/tls_tests.rs`, `async-nats/tests/tls_options.rs`, and `async-nats/tests/root_certificates.rs` cover TLS connection setup, custom root CA loading, and option combinations.
- `nats/tests/auth_tls.rs` covers both hostname-based and IP-based TLS, demonstrating that a certificate without the correct SAN entry correctly causes the connection to fail.

**Crypto backend selection.** `async-nats/src/crypto.rs` wraps SHA-256 hashing behind a `crypto_backend` alias that resolves to either `ring` or `aws_lc_rs` depending on which Cargo feature is enabled:

```rust
#[cfg(feature = "aws-lc-rs")]
use aws_lc_rs as crypto_backend;
#[cfg(not(feature = "aws-lc-rs"))]
use ring as crypto_backend;

#[cfg(not(any(feature = "aws-lc-rs", feature = "ring")))]
compile_error!("Please enable the `aws-lc-rs` or `ring` feature");
```

This is governed by code rule `NATSRS-010-2`: neither backend may be hard-coded as an unconditional dependency, every call into a crypto backend must be feature-gated, and CI must exercise all three combinations (`ring`, `aws-lc-rs`, and the FIPS-oriented `aws-lc-rs` sub-feature). When you add code that touches hashing or signing, gate it the same way `crypto.rs` does — do not assume `ring` is always present.

### Secure Credential Storage in Memory

The legacy synchronous `nats` crate defines a dedicated `SecureString` type (`nats/src/secure_wipe.rs`) that is used to hold JWTs, NKey seeds, and signed nonces so that sensitive material is not left behind in process memory longer than necessary (it also backs the `jwt_kp` and `sign_nonce` return values in `nats/src/auth_utils.rs`). When extending authentication code in the `nats` crate, prefer wrapping new secret-bearing values in `SecureString` rather than plain `String`.

The async `auth_utils.rs` loads `.creds` file contents with `tokio::fs::read_to_string` directly into a plain `String` rather than a wiping wrapper — be mindful of this difference if you port code between the two crates.

> **Note.** Neither crate implements any form of on-disk credential storage (there is no keychain or encrypted file store in this repository). Callers are responsible for protecting `.creds` files and PEM key files on the filesystem; this library only reads them.

### Preventing Accidental Credential Leakage

- `Auth` (`async-nats/src/auth.rs`) deliberately does not derive `Debug`, so a stray `{:?}` on a `ConnectOptions`/`Auth` value cannot dump a JWT, password, or token to logs.
- The `#[allow(dead_code)]` annotation on `Auth::signature_callback` is a deliberate, commented use of the one exemption code rule `NATSRS-008-3` allows: suppressions must carry a justification rather than being silently applied.

---

## Input Validation and Sanitization

NATS subjects, headers, and payloads are the primary untrusted/structured inputs this library parses from the wire and validates before constructing from user input.

### Subject Validation

`async-nats/src/subject.rs` defines `Subject`, a UTF-8-validated, zero-copy (`Bytes`-backed) type that validates wildcard placement (`*`, `>`) before a subject is used to publish or subscribe. Constructing a `Subject` from untrusted input (for example, a subject name built from a user-supplied string) goes through this validation rather than being passed to the wire as a raw string.

### Header Parsing

`async-nats/src/header.rs` defines `HeaderMap`, modeled on `http::header`'s API, with deserialization support for both the current and legacy NATS header wire formats. Because headers arrive from the network, this module is the parsing boundary between untrusted bytes and the structured header values the rest of the client works with.

### Protocol Frame Parsing

`async-nats/src/connection.rs` is the framed read/write layer that parses `ServerOp`/`ClientOp` protocol frames over the live socket. This is the most security-sensitive parsing path in the crate, since it directly consumes bytes from the network (including from a potentially compromised or misbehaving server). `async-nats/src/status.rs` defines the `StatusCode` type (100-999) used to interpret status/description fields coming back from the server — treat any new status or protocol field the same way: as untrusted input to be parsed into a typed value, not matched against raw strings ad hoc.

### Serialization Hygiene (JetStream / KV / Object Store)

Several code rules enforce consistent, correct (de)serialization of structured data exchanged with the server, which is itself a form of input validation discipline:

- **`NATSRS-003`** — every `Option<T>` field in a serializable struct must carry `#[serde(skip_serializing_if = "Option::is_none")]`, and default-valued fields must use `is_default`, keeping wire payloads minimal.
- **`NATSRS-004` / `NATSRS-005-2`** — `Duration` fields must be annotated with `#[serde(with = "serde_nanos")]` (the NATS JetStream wire format is raw nanoseconds); using the default serde representation would silently produce an incorrect payload rather than an error.
- **`NATSRS-005`** — `time::OffsetDateTime` fields must use `#[serde(with = "rfc3339")]` (or `rfc3339::option`), matching the server's RFC-3339 timestamp format.

These rules apply across `async-nats/src/**/*.rs` and `nats/src/**/*.rs`. Getting them wrong does not just break interoperability — a malformed duration or timestamp silently accepted by a loose deserializer is exactly the kind of input-validation gap that leads to downstream logic errors.

### User-Supplied Data in Examples

The example binaries under `nats/examples/` illustrate the trust boundary clearly: `nats/examples/nats-box/main.rs` accepts a subject and message body from CLI arguments (`structopt`) and publishes them directly — appropriate for a developer utility, but a reminder that any production use of this crate that accepts external input for a subject or payload should validate it (e.g. via `Subject`) before use, rather than trusting caller-supplied strings.

---

## Common Security Vulnerabilities and Mitigations

| Risk | Where it could arise | Mitigation in this repository |
|---|---|---|
| Credential leakage via `Debug`/logs | `Auth`, `ConnectOptions` | `Auth` does not derive `Debug`; JWTs/tokens/passwords are never printed by default formatting |
| Plaintext credential transport | Any connection without TLS | TLS support in `async-nats/src/tls.rs` and `nats/src/auth_utils.rs`; `nats/tests/auth_tls.rs` proves a connection without certs fails closed |
| Certificate/hostname confusion | TLS handshake | `nats/tests/auth_tls.rs::ip_basic_tls` exercises IP-based SANs explicitly; the base `basic_tls` test proves an IP connection without a matching SAN entry is rejected |
| Expired/invalid JWT causing silent auth failure | Long-lived connections using JWT auth | The fork's `auth_url_callback` (`async-nats/src/options.rs`) + `Connector::handle_auth_error` transparently refresh the JWT on `Authorization Violation` instead of leaving the connection dead |
| Regex-based denial-of-service / repeated compilation cost | `.creds` file parsing (`auth_utils.rs` in both crates) | `NATSRS-009` mandates a single lazily-initialized static regex (`LazyLock`/`Lazy`), avoiding recompilation per call and keeping the parsing path predictable |
| Memory-leaking secrets | NKey seeds, JWTs, signed nonces in the `nats` crate | `SecureString` (`nats/src/secure_wipe.rs`) wraps secret-bearing values returned by `jwt_kp` and `sign_nonce` |
| Ad-hoc, inconsistent error types masking failure modes | Any public fallible API | `NATSRS-001` / `NATSRS-001-2` require every public error to be `Error<Kind>` with a dedicated `*ErrorKind` enum — this applies to auth, TLS, and crypto code paths, so a connection or auth failure is always a typed, matchable error, never a stringly-typed catch-all |
| Lost error context when wrapping a lower-level cause | `From` impls converting I/O/channel errors into domain errors | `NATSRS-002` / `NATSRS-003-2` require `Error::with_source(kind, cause)` so the underlying cause is preserved in the error chain, which matters for diagnosing auth/TLS failures in production |
| Silent build without a crypto backend | Cargo feature combinations | `NATSRS-010-2` requires the `cargo hack` `check_features` job to enforce `--at-least-one-of aws-lc-rs,ring`, preventing a feature-less (and therefore non-functional) TLS build from compiling |
| Compiler warnings hiding real issues | Any source file | `NATSRS-008-3` enforces `RUSTFLAGS=-D warnings` and `clippy --deny clippy::all` across benches, tests, examples, and all features in CI |

### A Note on Memory Safety

As a Rust codebase, this repository benefits from the language's memory-safety guarantees for the vast majority of parsing and connection-handling code. The principal residual risks are therefore protocol-logic bugs (misinterpreting a `ServerOp`, mishandling a reconnect race) and credential-handling bugs (the leakage/storage risks tabulated above), rather than classic memory-corruption vulnerabilities.

---

## Security Testing and Code Review Guidelines

### Test Layout

Authentication and transport-security behavior is covered by dedicated integration test files rather than being folded into general-purpose tests:

| Crate | Test file | Covers |
|---|---|---|
| `nats` | `nats/tests/auth_nkey.rs` | NKey challenge-response |
| `nats` | `nats/tests/auth_tls.rs` | mTLS, root CA loading, hostname vs IP SAN matching |
| `nats` | `nats/tests/auth_token.rs` | Bearer token auth and token override via URL |
| `nats` | `nats/tests/auth_user_pass.rs` | Username/password auth and override via URL |
| `async-nats` | `async-nats/tests/jwt_tests.rs` | JWT + `.creds` file auth, multi-server JWT reconnect |
| `async-nats` | `async-nats/tests/nkey_tests.rs` | NKey-based auth for the async client |
| `async-nats` | `async-nats/tests/tls_tests.rs`, `tls_options.rs`, `root_certificates.rs` | TLS connection setup and option permutations |
| `async-nats` | `async-nats/tests/connection_failure_log.rs` | Connection-failure logging behavior |
| `async-nats` | `async-nats/tests/abandoned_request_tests.rs` | Memory is freed for abandoned in-flight requests (resource-exhaustion mitigation) |

Per code rule `NATSRS-010-3`, any test that needs a live server must obtain it through the `nats-server` crate's helpers — `nats_server::run_server(cfg)`, `run_basic_server()`, or `run_cluster(cfg)` — never by hard-coding an address or managing a server process by hand. The returned `Server`/`Cluster` handle implements `Drop` to kill the process and clean up JetStream storage automatically, which keeps auth/TLS tests (which spin up many short-lived server instances, as `jwt_reconnect` does with three servers) from leaking processes or temp directories.

### Running the Security-Relevant Test Suites Locally

```bash
# Requires a nats-server binary on $PATH
cargo test --manifest-path async-nats/Cargo.toml

# Exercise a specific auth/TLS integration test file
cargo test --manifest-path async-nats/Cargo.toml --test jwt_tests
cargo test --manifest-path async-nats/Cargo.toml --test tls_tests

# nats (legacy) crate auth tests
cargo test --manifest-path nats/Cargo.toml --test auth_tls
cargo test --manifest-path nats/Cargo.toml --test auth_nkey
```

Install a local `nats-server` binary first if one is not already available:

```bash
# macOS
brew install nats-server
```

### Code Review Checklist for Security-Sensitive Changes

When reviewing a pull request that touches `async-nats/src/auth.rs`, `auth_utils.rs`, `crypto.rs`, `tls.rs`, `options.rs`, or their `nats/src` equivalents, confirm:

- **Error handling (`NATSRS-001`, `NATSRS-001-2`, `NATSRS-002`, `NATSRS-002-2`, `NATSRS-003-2`)** — new fallible paths return `Error<Kind>` with a dedicated, `Display`-implementing `*ErrorKind` enum; wrapped causes use `Error::with_source`, not `Error::new`.
- **Regex hygiene (`NATSRS-009`)** — any new `Regex` is a `static` behind `Lazy`/`LazyLock`, never constructed inline in a hot path such as `.creds` parsing.
- **Crypto backend gating (`NATSRS-010-2`)** — new crypto-backend calls are behind `#[cfg(feature = "ring")]` / `#[cfg(feature = "aws-lc-rs")]`, never unconditional.
- **Server-version gating (`NATSRS-006`, `NATSRS-007-2`, `NATSRS-007-3`)** — any field or method that depends on a NATS server capability is wrapped in the matching `server_2_10` / `server_2_11` / `server_2_12` feature.
- **Serde correctness (`NATSRS-003`, `NATSRS-004`, `NATSRS-005`, `NATSRS-005-2`)** — `Option` fields carry `skip_serializing_if`, `Duration` fields use `serde_nanos`, `OffsetDateTime` fields use `rfc3339`.
- **License header (`NATSRS-008`)** — the file still begins with the Apache-2.0 NATS Authors header.
- **No new compiler/clippy warnings (`NATSRS-008-3`)** — the PR passes with `RUSTFLAGS=-D warnings` and `clippy --deny clippy::all --benches --tests --examples --all-features`.
- **Cross-repo impact** — if a public symbol under `async-nats/src/` or `nats/src/` changes signature (especially `Client`, `ConnectOptions`, `auth_url_callback`), check whether `OpenFrame OSS Frontend` or `OpenFrame OSS Library` pin it before merging, since both are confirmed consumers of `async_nats`.

For broader contribution and review process expectations beyond the security-specific checklist above, see `../contributing/guidelines.md`.

---

## Environment Variables and Secrets Management

This repository is a client library, not a deployed service: it does not itself read process environment variables for configuration, and it has no `.env` file, Docker Compose file, or CLI bootstrap script in its own tree (there is no `package.json` or `pom.xml` here either — it is a pure Cargo workspace). Secrets management is therefore entirely about **what the caller supplies to the builder APIs**, not about variables this crate consumes.

### What Counts as a Secret Here

- JWTs and NKey seeds loaded from `.creds` files (`auth_utils.rs` in both crates).
- Bearer tokens passed to `ConnectOptions::token` / `nats::Options::with_token`.
- Usernames/passwords passed to `ConnectOptions::user_and_password` / `nats::Options::with_user_pass`.
- TLS client private keys loaded via `nats::Options::client_cert` or `async-nats/src/tls.rs`.
- Whatever credential the application's `auth_url_callback` implementation fetches from its auth service (e.g. a freshly issued JWT) — this crate only stores and resends it, it does not persist it.

### Handling Guidance

- **Do not hard-code credentials in example or test code that ships to production.** The test suite under `nats/tests/` and `async-nats/tests/` uses fixture config files (e.g. `tests/configs/jwt.conf`, `tests/configs/nkey.conf`, `tests/configs/user_pass.conf`) and fixture `.creds`/PEM files under `tests/configs/certs/` — these are test-only fixtures, not production secret material, and must never be reused as real credentials.
- **Keep `.creds` and private-key files out of version control** in any application that depends on this crate; this library only reads these files from a path you provide (`with_credentials_file`, `client_cert`), it never embeds or caches them elsewhere.
- **Prefer the JWT refresh callback over long-lived static tokens** where the deployment supports it: `auth_url_callback` lets an application avoid storing a long-lived JWT at all, fetching a short-lived one from the OpenFrame Auth API on demand instead.
- **Wrap new secret-bearing values in `SecureString`** (`nats/src/secure_wipe.rs`) when extending the `nats` crate's auth path, following the existing pattern in `jwt_kp` and `sign_nonce`.
- **Treat server URLs containing embedded tokens carefully.** `nats/tests/auth_token.rs` and `auth_user_pass.rs` demonstrate that a token or username/password can be embedded directly in the connection URL (`client_url_with_token`, `client_url_with`); such URLs are themselves secret material and must be handled with the same care as a raw token or password.

For how to configure environment variables in local development setups of applications that consume this crate, see `../setup/environment.md`. For general local development workflow, see `../setup/local-development.md`.

---

## Related Reading

- Architecture and component relationships: `../architecture/README.md`, `../../reference/architecture/overview.md`, `../../reference/architecture/ecosystem.md`.
- Testing setup and general test conventions: `../testing/README.md`.
- Project setup and prerequisites: `../../getting-started/prerequisites.md`, `../../getting-started/quick-start.md`.
