
# Architecture Overview

## What This Repository Is

`nats.rs` is the Flamingo-maintained fork of the official Rust client for the [NATS.io](https://nats.io) messaging system. It is a **library repository** (no backend service, no frontend): it publishes Rust crates that other OpenFrame repositories pull in as dependencies to talk to NATS.

The workspace defined in `Cargo.toml` builds two of the four published crates (`async-nats` and `nats-server`); the legacy `nats` crate and its `nats/nats_test_server` helper are excluded from the default workspace build but still published as independent crates:

| Ecosystem | Crate | Version | Role |
|---|---|---|---|
| cargo | `async_nats` | 0.53.1 | Primary, actively developed async client (Tokio-based) |
| cargo | `nats_server` | 0.1.0 | Test-helper crate that spawns a real `nats-server` process for integration tests/benches |
| cargo | `nats` | 0.26.0 | Legacy synchronous client — deprecated |
| cargo | `nats_test_server` | 0.3.0 | Intentionally buggy NATS server used to fault-inject error paths against the `nats` crate |

The repository has **no recorded upstream dependencies** on other Flamingo/OpenFrame repositories — it sits at the foundation of the dependency graph.

## High-Level Architecture

The core of the repository is `async-nats`: a `ConnectOptions` builder that produces a cloneable `Client` handle backed by a `Connector`/`Connection` pair managing the TCP/TLS/WebSocket socket and the reconnect loop. JetStream, Key-Value, Object Store, and the Service API are all layered on top of the same `Client`.

Flamingo's distinguishing addition over the upstream `nats-io/nats.rs` project is an automatic **JWT token refresh callback** (`auth_url_callback`) that lets a connecting client silently fetch a fresh JWT from the OpenFrame Auth API and reconnect whenever the server reports an `Authorization Violation`, with no interruption visible to publishers or subscribers.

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

The same diagram is checked into the repository at `docs/diagrams/architecture/Architecture-Diagram.mmd` and can also be opened directly in the [Mermaid Live Editor](https://mermaid.live).

## Core Components

| Component | Location | Responsibility |
|---|---|---|
| `Client` | `async-nats/src/client.rs` | Cloneable, `Arc`-backed handle for publish/subscribe/request; exposes a `traits` submodule (`Publisher`, `Subscriber`, `Requester`) |
| `ConnectOptions` | `async-nats/src/options.rs` | Builder for all connection configuration: TLS, auth, reconnect policy, and the fork-specific `auth_url_callback` for JWT refresh |
| `Auth` | `async-nats/src/auth.rs` | Holds JWT, NKey, username/password, token and signature callback used during the CONNECT handshake |
| `auth_utils` | `async-nats/src/auth_utils.rs` | Parses `.creds` files into JWT + NKey pairs (via the `nkeys` crate) |
| `Connector` | `async-nats/src/connector.rs` | Manages the server pool, reconnect/backoff loop, and TLS/plain/WebSocket socket setup |
| `Connection` | `async-nats/src/connection.rs` | Framed read/write buffer over the live socket; parses `ServerOp`/`ClientOp` protocol frames |
| `Message` / `OutboundMessage` | `async-nats/src/message.rs` | Core NATS message representation (subject, payload, headers, reply) |
| `HeaderMap` | `async-nats/src/header.rs` | NATS message headers, with an `http::header`-like API and legacy-format deserialization support |
| `Subject` | `async-nats/src/subject.rs` | UTF-8-validated, zero-copy (`Bytes`-backed) subject type with wildcard validation |
| `StatusCode` | `async-nats/src/status.rs` | NATS protocol status codes (100-999) used in message status/description |
| `Error<Kind>` | `async-nats/src/error.rs` | Generic error wrapper every public API error is built from |
| `crypto` | `async-nats/src/crypto.rs` | SHA-256 abstraction over the `ring` or `aws-lc-rs` backend, selected by feature flag |
| `datetime` | `async-nats/src/datetime.rs` | `DateTime` alias over `time::OffsetDateTime` or `chrono::DateTime<Utc>`, selected by the `chrono` feature |
| `id_generator` | `async-nats/src/id_generator.rs` | Inbox/nonce ID generation via NUID (default) or a `rand` fallback |
| JetStream module | `async-nats/src/jetstream/` | Streams, consumers, Key-Value and Object Store built on top of Core NATS |
| Service API | `async-nats/src/service/mod.rs`, `async-nats/src/service/endpoint.rs`, `async-nats/src/service/error.rs` | Implements the `$SRV` service discovery/stats protocol (`ServiceExt`, `Service`, `Endpoint`) |
| `nats` crate | `nats/src/` | Legacy synchronous client — deprecated, no longer actively maintained |
| `nats-server` crate | `nats-server/src/lib.rs` | Test-helper crate that spawns a real `nats-server` binary for integration tests and benches |
| `nats_test_server` crate | `nats/nats_test_server/src/lib.rs` | Fault-injecting fake server used by the `nats` crate's test suite |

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

This diagram is also stored at `docs/diagrams/architecture/Component-Relationships.mmd`.

## Data Flow: JWT Refresh Sequence

The sequence below is the fork's signature behavior: a client whose JWT has expired is transparently reconnected using a fresh token obtained from the OpenFrame Auth API, without the caller's publish/subscribe code observing any error.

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

This diagram is also stored at `docs/diagrams/architecture/Jwt-Refresh-Sequence.mmd`. In plain text, the failure/retry path flows as follows:

```text
ConnectErrorKind::AuthorizationViolation
  -> Connector::handle_auth_error()
      -> calls options.auth_url_callback (async fn() -> Result<String, AuthError>)
          -> fetches fresh JWT from OpenFrame Auth API
              -> updates options.auth.jwt
                  -> retries connection loop
```

> Any code calling into this crate should treat the JWT refresh as an internal reliability feature: publishers and subscribers do not need to catch or retry `Authorization Violation` errors themselves — the `Connector` handles the reconnect loop automatically when `auth_url_callback` is configured.

## Resilience: Server Pool and Reconnection

Beyond JWT refresh, `Connector` also owns a **server pool** with custom reconnect behavior, verified by the integration tests in `async-nats/tests/server_pool_tests.rs`, `async-nats/tests/server_pool_parity_tests.rs`, and `async-nats/tests/discovered_servers.rs`:

- `Client::server_pool()` returns a snapshot of known servers, including ones discovered dynamically from a cluster's `connect_urls` (`is_discovered: true`).
- `Client::set_server_pool()` replaces the pool explicitly and resets the `max_reconnects` attempt counter, while preserving `did_connect` state for servers that overlap with the previous pool.
- `ConnectOptions::reconnect_to_server_callback` lets an application steer which server is tried next on reconnect; returning `None` falls back to the client's default server-selection behavior.
- `Client::force_reconnect()` triggers an immediate reconnect attempt, used both by the test suite and by applications that want to react to external signals (e.g., a DNS change) without waiting for the client to detect a dead connection itself.

## Key Design Decisions

- **Split sync vs. async clients, with sync deprecated.** The `nats` crate (0.26.0) is the original synchronous client and is explicitly marked `maintenance = { status = "deprecated" }` in `nats/Cargo.toml`. All new feature development happens in `async_nats`; the legacy crate and its `nats_test_server` helper are excluded from the default workspace (`exclude = ["nats", "nats/nats_test_server"]` in the root `Cargo.toml`) so they do not block or slow the main build.
- **Feature-gated server-version surface.** Any async-nats API that depends on a minimum NATS Server version must be gated behind a matching `server_2_NN` Cargo feature (`server_2_10`, `server_2_11`, `server_2_12`, `server_2_14`), all enabled by default. This keeps the published crate usable against older servers while still exposing newer server capabilities (KV/stream compression, per-key TTL, consumer pause) to opt-in consumers.
- **Pluggable cryptography backend.** SHA-256 is abstracted in `async-nats/src/crypto.rs` behind either the `ring` feature (default) or `aws-lc-rs` (FIPS-compatible). The `fips` feature additionally forwards `aws_lc_rs` into the WebSocket handshake's SHA-1 digest computation so the whole TLS/WS path stays inside the FIPS module when required.
- **Datetime backend chosen once per build.** `async-nats/src/datetime.rs` exposes a single `DateTime` type alias backed by `time::OffsetDateTime` by default, or `chrono::DateTime<Utc>` when the `chrono` feature is enabled anywhere in the dependency graph (Cargo feature unification). `time` remains compiled regardless, since `jetstream` and `service` depend on it directly, and acts as the fallback.
- **ID generation defaults to NUID, with a fallback.** The `nuid` feature (enabled by default) uses the NUID algorithm for inbox subjects and object-store nonces; disabling it falls back to `rand`-based alphanumeric IDs, via `async-nats/src/id_generator.rs`.
- **Native certificate trust is opt-in via a feature, not automatic.** The `native-certs` feature pulls in `rustls-native-certs` so the client can fall back to the platform's root certificate store when no explicit TLS roots are configured. Without it, callers must supply roots explicitly (`add_root_certificates` or `tls_client_config`), which keeps the dependency — and its macOS `Security.framework` linkage requirement when cross-compiling — opt-in rather than forced on every consumer.
- **JWT refresh is additive, not a protocol fork.** `auth_url_callback` sits inside the existing `ConnectOptions`/`Auth` builder and is only invoked from `Connector::handle_auth_error()` on an `Authorization Violation`; it does not change the CONNECT handshake shape used by upstream NATS, keeping this fork wire-compatible with stock `nats-server` and with the upstream `nats-io/nats.rs` client behavior for every caller who does not set the callback.
- **Transport abstraction over TCP, TLS and WebSockets.** `Connector` and `Connection` treat TCP/TLS and WebSocket (`tokio-websockets`, behind the `websockets` feature) as interchangeable byte streams, letting JetStream, KV, Object Store, and the Service API be written once against `Client` regardless of which transport carried the handshake.

## How Other Repositories Depend On This One

This repository has no upstream dependencies on other Flamingo/OpenFrame repositories; it is consumed by:

| Repository | Crate | Pinned Version | File That Imports It |
|---|---|---|---|
| [OpenFrame OSS Frontend](https://github.com/flamingo-stack/openframe-oss-frontend) | `async_nats` | unversioned pin | `apps/desktop/src-tauri/src/nats.rs` |
| [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) | `async_nats` | 0.53.1 | `clients/openframe-client/src/services/nats_connection_manager.rs` |

Both confirmed consumers use `async_nats::Client` directly. Because index coverage across the organization is **partial** — one repository is not currently visible to the graph — the absence of additional listed consumers does not prove no one else depends on this crate. Any public symbol in `async_nats` (notably `Client`, `ConnectOptions`, and `auth_url_callback`) should be treated as a cross-repository API surface before being renamed or removed.

```mermaid
flowchart LR
  r_c4894568bcce4be89f8df71c["NATS Rust Client"]
  r_3d64a44c28ad44118397f9a9["OpenFrame OSS Frontend"]
  r_01d21e68fc3743ce874eef90["OpenFrame OSS Library"]
  r_01d21e68fc3743ce874eef90 -->|"cargo 0.53.1"| r_c4894568bcce4be89f8df71c
  r_3d64a44c28ad44118397f9a9 -->|"cargo"| r_c4894568bcce4be89f8df71c
```

This graph is also stored at `docs/diagrams/architecture/Graph.mmd`.

## Where To Go Next

For environment setup and running the build locally, see the development setup guide (`../setup/environment.md` and `../setup/local-development.md`). For details on testing conventions and the integration test suite, see the testing guide (`../testing/README.md`). For security-sensitive handling of credentials, TLS, and the JWT refresh callback, see the security guide (`../security/README.md`). For how to propose a change, see the contributing guidelines (`../contributing/guidelines.md`).
