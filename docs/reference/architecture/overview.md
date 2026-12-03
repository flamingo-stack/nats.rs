# nats.rs Module Documentation

## Overview

`nats.rs` is the Flamingo-maintained fork of the official Rust client for the [NATS.io](https://nats.io) messaging system. The repository publishes the primary async crate `async_nats` (plus a legacy synchronous `nats` crate and two test-helper crates, `nats_server` and `nats_test_server`), giving Rust services a Tokio-based, idiomatic API for Core NATS pub/sub, JetStream persistence, Key-Value and Object stores, and the Service API. Flamingo's distinguishing addition over upstream is an automatic **JWT token refresh callback** (`auth_url_callback`) that lets a connecting client silently fetch a fresh JWT from the OpenFrame Auth API and reconnect whenever the server reports an `Authorization Violation`, with no interruption visible to publishers or subscribers.

## Architecture

The crate is organized around a `ConnectOptions` builder that produces a cloneable `Client` handle backed by a `Connector`/`Connection` pair managing the actual TCP/TLS/WebSocket socket and reconnect loop. JetStream, Key-Value, Object Store and the Service API are all built as higher-level contexts layered on top of the same `Client`.

### Architecture Diagram

```mermaid
graph TD
    App["OpenFrame Service / User Application"]
    ConnOpts["ConnectOptions (builder)"]
    Auth["Auth (JWT / NKey / Token / Password)"]
    AuthCB["auth_url_callback (JWT Refresh)"]
    OFAuth["OpenFrame Auth API"]
    Connector["Connector (reconnect loop)"]
    Connection["Connection (TCP / TLS / WS)"]
    NATS["NATS Server"]
    Client["Client (cloneable handle)"]
    JetStream["JetStream Context"]
    KV["Key-Value Store"]
    ObjStore["Object Store"]
    SvcAPI["Service API"]

    App --> ConnOpts
    ConnOpts --> Auth
    ConnOpts --> AuthCB
    AuthCB --> OFAuth
    ConnOpts --> Connector
    Connector --> Connection
    Connection --> NATS
    Connector --> Client
    Client --> JetStream
    JetStream --> KV
    JetStream --> ObjStore
    Client --> SvcAPI
```

The JWT refresh path is the key fork-specific behavior:

```text
ConnectErrorKind::AuthorizationViolation
  -> Connector::handle_auth_error()
      -> calls options.auth_url_callback (async fn() -> Result<String, AuthError>)
          -> fetches fresh JWT from OpenFrame Auth API
              -> updates options.auth.jwt
                  -> retries connection loop
```

## Core Components

| Component | Location | Responsibility |
|---|---|---|
| `Client` | `async-nats/src/client.rs` | Cloneable, `Arc`-backed handle for publish/subscribe/request; exposes `traits` submodule (`Publisher`, `Subscriber`, `Requester`) per `NATSRS-006-2` |
| `ConnectOptions` | `async-nats/src/options.rs` | Builder for all connection configuration: TLS, auth, reconnect policy, `auth_url_callback` for JWT refresh |
| `Auth` | `async-nats/src/auth.rs` | Holds JWT, NKey, username/password, token and signature callback used during the CONNECT handshake |
| `auth_utils` | `async-nats/src/auth_utils.rs` | Parses `.creds` files into JWT + NKey pairs (via `nkeys`) |
| `Connector` | `async-nats/src/connector.rs` | Manages the server pool, reconnect/backoff loop, and TLS/plain/WebSocket socket setup |
| `Connection` | `async-nats/src/connection.rs` | Framed read/write buffer over the live socket; parses `ServerOp`/`ClientOp` protocol frames |
| `Message` / `OutboundMessage` | `async-nats/src/message.rs` | Core NATS message representation (subject, payload, headers, reply) |
| `HeaderMap` | `async-nats/src/header.rs` | NATS message headers, `http::header`-like API with legacy-format deserialization support |
| `Subject` | `async-nats/src/subject.rs` | UTF-8-validated, zero-copy (`Bytes`-backed) subject type with wildcard validation |
| `StatusCode` | `async-nats/src/status.rs` | NATS protocol status codes (100-999) used in message status/description |
| `Error<Kind>` | `async-nats/src/error.rs` | Generic error wrapper every public API error is built from (`NATSRS-001`) |
| `crypto` | `async-nats/src/crypto.rs` | SHA-256 abstraction over `ring` or `aws-lc-rs` backends, selected by feature flag |
| `datetime` | `async-nats/src/datetime.rs` | `DateTime` alias over `time::OffsetDateTime` or `chrono::DateTime<Utc>`, selected by the `chrono` feature |
| `id_generator` | `async-nats/src/id_generator.rs` | Inbox/nonce ID generation via NUID (default) or rand fallback |
| `jetstream` module (not shown above) | `async-nats/src/jetstream/` | Streams, consumers, Key-Value and Object Store built on Core NATS |
| `nats` crate | `nats/` | Legacy synchronous client — deprecated, no longer actively maintained |
| `nats-server` crate | `nats-server/` | Test-helper crate that spawns a real `nats-server` binary for integration tests and benches |

## Component Relationships

```mermaid
flowchart TD
    Options["ConnectOptions"] --> AuthMod["Auth"]
    Options --> AuthCallback["auth_url_callback"]
    Options --> ConnectorMod["Connector"]
    ConnectorMod --> ConnectionMod["Connection"]
    ConnectorMod --> TlsMod["tls.rs"]
    ConnectionMod --> HeaderMod["header.rs"]
    ConnectionMod --> StatusMod["status.rs"]
    ConnectorMod --> ClientMod["Client"]
    ClientMod --> MessageMod["message.rs"]
    ClientMod --> SubjectMod["subject.rs"]
    ClientMod --> ErrorMod["error.rs"]
    AuthMod --> AuthUtilsMod["auth_utils.rs"]
    AuthUtilsMod --> CryptoMod["crypto.rs"]
    ClientMod --> JetStreamMod["jetstream context"]
    JetStreamMod --> KvMod["jetstream::kv"]
    JetStreamMod --> ObjMod["jetstream::object_store"]
    JetStreamMod --> DatetimeMod["datetime.rs"]
    ClientMod --> IdGenMod["id_generator.rs"]
```

## Data Flow

The following sequence shows the fork's signature behavior: a client whose JWT has expired is transparently reconnected using a fresh token obtained from the OpenFrame Auth API, without the caller's publish/subscribe code observing any error.

### Jwt Refresh Sequence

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
    Connector->>Connector: handle_auth_error()
    Connector->>OFAuth: invoke auth_url_callback()
    OFAuth-->>Connector: fresh JWT
    Connector->>Connector: update options.auth.jwt
    Connector->>Server: reconnect with new JWT
    Server-->>Connector: +OK
    Connector-->>Client: connection restored
    Client-->>App: publish or subscribe resumes transparently
```

## Key Files

| File | Purpose |
|---|---|
| `async-nats/src/lib.rs` | Crate root; top-level docs, `connect()` and `jetstream::new()` entry points |
| `async-nats/src/client.rs` | `Client` struct, `PublishError`/`PublishErrorKind`, `traits` submodule |
| `async-nats/src/options.rs` | `ConnectOptions` builder, including `auth_url_callback`, TLS and reconnect configuration |
| `async-nats/src/auth.rs` | `Auth` struct carrying JWT/NKey/token/signature-callback state |
| `async-nats/src/auth_utils.rs` | `.creds` file parsing (JWT + NKey extraction) |
| `async-nats/src/connector.rs` | Server pool, reconnect loop, `Server`/`ReconnectToServer` types |
| `async-nats/src/connection.rs` | Framed protocol connection, buffered reads/writes over TCP/TLS/WS |
| `async-nats/src/tls.rs` | Certificate/key loading and `rustls::ClientConfig` construction |
| `async-nats/src/message.rs` | `Message` and `OutboundMessage` types |
| `async-nats/src/header.rs` | `HeaderMap` with backward-compatible (de)serialization |
| `async-nats/src/subject.rs` | `Subject` validated UTF-8 subject type |
| `async-nats/src/error.rs` | Generic `Error<Kind>` used by every public error type |
| `async-nats/src/datetime.rs` | `DateTime` backend abstraction (`time` vs `chrono`) |
| `async-nats/src/crypto.rs` | SHA-256 abstraction (`ring` vs `aws-lc-rs`) |
| `async-nats/examples/` | Runnable examples: core pub/sub, JetStream, KV, request/reply, queue groups, local address binding |
| `async-nats/benches/` | Criterion benchmarks for publish/subscribe/request throughput and JetStream sync/async publish |
| `async-nats/tests/` | Integration tests, including `abandoned_request_tests.rs` which verifies memory is freed for abandoned requests |
| `nats/src/client.rs` | Legacy synchronous `Client` (deprecated) |
| `nats-server/` | Test-helper crate (`run_basic_server`, `run_server`) that launches a real `nats-server` process |

## Dependencies

### Published Artifacts

Per the ecosystem graph, this repository publishes four cargo artifacts:

| Ecosystem | Artifact | Version |
|---|---|---|
| cargo | `async_nats` | 0.53.1 |
| cargo | `nats_server` | 0.1.0 |
| cargo | `nats` | 0.26.0 |
| cargo | `nats_test_server` | 0.3.0 |

`async_nats` is the actively developed primary crate; `nats` is the deprecated legacy synchronous client; `nats_server` and `nats_test_server` are test-helper crates used by the test and bench suites (see `nats-server/` and references to `nats_server::run_basic_server()` in `async-nats/benches/core_nats.rs` and `async-nats/tests/abandoned_request_tests.rs`).

### Upstream Dependencies

No upstream repository dependencies are recorded for this repository in the code graph — it is a foundational library consumed by other repositories but does not itself depend on other Flamingo/OpenFrame repositories.

### Downstream Consumers

| Repository | Artifact | Pinned Version | Edge |
|---|---|---|---|
| [OpenFrame OSS Frontend](https://github.com/flamingo-stack/openframe-oss-frontend) | `async_nats` | n/a (unversioned pin) | cargo |
| [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) | `async_nats` | 0.53.1 | cargo |

Both consumers depend on `async_nats` directly; `openframe-oss-lib`'s `clients/openframe-client` crate is a confirmed consumer, and `openframe-oss-frontend`'s `apps/desktop/src-tauri` Tauri backend also pins the crate. Because the index coverage is **partial** (one repository is not currently visible to the graph), the absence of further listed consumers does not prove no one else depends on this crate — any public symbol here (notably `Client`, `ConnectOptions`, and `auth_url_callback`) should be treated as a cross-repository API surface before being renamed or removed.

### Graph

```mermaid
flowchart LR
  r_c4894568bcce4be89f8df71c["NATS Rust Client"]
  r_3d64a44c28ad44118397f9a9["OpenFrame OSS Frontend"]
  r_01d21e68fc3743ce874eef90["OpenFrame OSS Library"]
  r_01d21e68fc3743ce874eef90 -->|"cargo 0.53.1"| r_c4894568bcce4be89f8df71c
  r_3d64a44c28ad44118397f9a9 -->|"cargo"| r_c4894568bcce4be89f8df71c
```

### Feature Flags

| Flag | Effect |
|---|---|
| `ring` (default) | SHA-256 via the `ring` crate (`async-nats/src/crypto.rs`) |
| `aws-lc-rs` | SHA-256 via AWS-LC (FIPS-compatible) |
| `chrono` | Switches the `DateTime` type alias from `time::OffsetDateTime` to `chrono::DateTime<Utc>` across the whole build (feature-unification caveat documented in `async-nats/src/datetime.rs`) |
| `websockets` | Enables WebSocket transport via `tokio-websockets` |
| `nkeys` | Enables NKey/Ed25519 signing and `.creds` file parsing |
| `nuid` (default) | Uses NUID for inbox/nonce ID generation; disabling falls back to `rand`-based IDs |
| `native-certs` | Falls back to the platform's root certificate store when no explicit roots are configured |
| `server_2_10` | NATS Server 2.10+ features (KV compression, stream compression) |
| `server_2_11` | NATS Server 2.11+ features (per-key TTL, consumer pause) |
| `server_2_12` | Further server 2.12+ gated features |
| `service` | NATS Service API (`$SRV` prefix) |

Per the active code rules (`NATSRS-006`, `NATSRS-007-2`, `NATSRS-007-3`), any API surface depending on a minimum server version must be gated behind the matching `server_2_NN` feature — this is enforced across `async-nats/src/**/*.rs`.

## CLI Commands

This repository does not ship an end-user CLI. Its functionality is exposed as library crates. Operational commands relevant to development and testing are:

```bash
# Build the whole workspace
cargo build --workspace

# Run the full async-nats test suite (requires nats-server on $PATH)
cargo test --manifest-path async-nats/Cargo.toml

# Run tests with server_2_10 feature set enabled
cargo test --manifest-path async-nats/Cargo.toml --features server_2_10

# Run tests with debug logging
RUST_LOG=async_nats=debug cargo test --manifest-path async-nats/Cargo.toml -- --nocapture
```

Install a local NATS server binary for tests and examples:

```bash
# macOS
brew install nats-server

# Linux — adjust version/arch as needed
curl -L https://github.com/nats-io/nats-server/releases/download/v2.10.4/nats-server-v2.10.4-linux-amd64.tar.gz | tar xz
sudo mv nats-server-v2.10.4-linux-amd64/nats-server /usr/local/bin/
```

Clone and build this fork directly:

```bash
git clone https://github.com/flamingo-stack/nats.rs.git
cd nats.rs
cargo build --workspace
```

## Contributing and Support

Flamingo does not use GitHub Issues or Discussions for this repository. Questions and community discussion happen on the OpenMSP Slack community (join at [openmsp.ai](https://www.openmsp.ai/)). Code changes are proposed directly as pull requests at [flamingo-stack/nats.rs](https://github.com/flamingo-stack/nats.rs/pulls).
