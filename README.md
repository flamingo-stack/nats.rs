
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://shdrojejslhgnojzkzak.supabase.co/storage/v1/object/public/public/doc-orchestrator/logos/1771371901777-lc3cse-logo-openframe-full-dark-bg.png">
    <source media="(prefers-color-scheme: light)" srcset="https://shdrojejslhgnojzkzak.supabase.co/storage/v1/object/public/public/doc-orchestrator/logos/1771372526604-k3y1w-logo-openframe-full-light-bg.png">
    <img alt="OpenFrame" src="https://shdrojejslhgnojzkzak.supabase.co/storage/v1/object/public/public/doc-orchestrator/logos/1771372526604-k3y1w-logo-openframe-full-light-bg.png" width="400">
  </picture>
</div>

<p align="center">
  <a href="LICENSE.md"><img alt="License" src="https://img.shields.io/badge/LICENSE-FLAMINGO%20AI%20Unified%20v1.0-%23FFC109?style=for-the-badge&labelColor=white"></a>
</p>

# NATS Rust Client

`nats.rs` is the Flamingo-maintained fork of the official Rust client for the [NATS.io](https://nats.io) messaging system. It publishes the primary async crate `async_nats` (plus a legacy synchronous `nats` crate and two test-helper crates, `nats_server` and `nats_test_server`), giving Rust services a Tokio-based, idiomatic API for Core NATS pub/sub, JetStream persistence, Key-Value and Object stores, and the Service API.

Flamingo's distinguishing addition over upstream is an automatic **JWT token refresh callback** (`auth_url_callback`) that lets a connecting client silently fetch a fresh JWT from the OpenFrame Auth API and reconnect whenever the server reports an `Authorization Violation`, with no interruption visible to publishers or subscribers.

This repository is a **library** — it publishes crates that other OpenFrame services consume, rather than running as a standalone server or application.

## Features

- **Core NATS messaging** — publish/subscribe, request/reply, queue groups, and wildcard subject matching, built on an async `Client` handle that is cheap to clone and share across tasks.
- **JetStream persistence** — streams, pull and push consumers, acknowledgment modes, message TTLs, mirrors/sources, and subject mapping/transforms, layered on top of the same `Client`.
- **Key-Value and Object stores** — higher-level JetStream-backed abstractions for simple state and blob storage.
- **Service API** — a structured way to expose request/reply endpoints as discoverable services.
- **Automatic JWT refresh** — the `auth_url_callback` option on `ConnectOptions` lets a connecting client recover from an expired JWT by calling back into the OpenFrame Auth API and reconnecting transparently, a Flamingo-specific addition over upstream NATS clients.
- **Pluggable TLS and transport** — TCP, TLS (via `rustls`), and WebSocket transports, with feature-gated crypto backends (`ring` or `aws-lc-rs`) and optional native root-certificate trust.
- **Feature-gated server compatibility** — functionality that depends on a minimum NATS Server version is gated behind `server_2_10`, `server_2_11`, `server_2_12`, and `server_2_14` feature flags.

## Published Crates

| Ecosystem | Artifact | Version | Status |
|---|---|---|---|
| cargo | `async_nats` | 0.53.1 | Actively developed, recommended |
| cargo | `nats` | 0.26.0 | Deprecated legacy synchronous client |
| cargo | `nats_server` | 0.1.0 | Test-helper — spawns a real `nats-server` process |
| cargo | `nats_test_server` | 0.3.0 | Intentionally buggy test server for fault-injection tests |

## Technology Stack

- **Rust** — Tokio-based async runtime, `rustls` for TLS, `ring`/`aws-lc-rs` for SHA-256, `nkeys` for Ed25519 signing, `tokio-websockets` for WebSocket transport.
- **bash** — supporting developer/test scripts.
- Workspace managed with Cargo (`resolver = "2"`), building `async-nats` and `nats-server` by default; the legacy `nats` crate and `nats/nats_test_server` are excluded from the default workspace and built separately.

## Architecture

`async_nats::connect` returns a cloneable `Client` backed by a `Connector`/`Connection` pair that owns the actual socket and reconnect loop. JetStream, Key-Value, Object Store, and the Service API are all layered on top of that same `Client` via the `ConnectOptions` builder.

```mermaid
flowchart TD
    App["OpenFrame Service / User Application"]
    ConnOpts["ConnectOptions Builder"]
    AuthCB["auth_url_callback (JWT Refresh)"]
    OFAuth["OpenFrame Auth API"]
    Connector["Connector (Reconnect Loop)"]
    NATS["NATS Server"]
    Client["Client (Cloneable Handle)"]
    JetStream["JetStream Context"]
    KV["Key-Value Store"]
    ObjStore["Object Store"]
    SvcAPI["Service API"]

    App --> ConnOpts
    ConnOpts --> AuthCB
    AuthCB --> OFAuth
    ConnOpts --> Connector
    Connector --> NATS
    Connector --> Client
    Client --> JetStream
    JetStream --> KV
    JetStream --> ObjStore
    Client --> SvcAPI
```

The fork-specific JWT refresh path: when the server reports an `Authorization Violation`, the `Connector` invokes `auth_url_callback` to fetch a fresh JWT from the OpenFrame Auth API, updates `options.auth.jwt`, and reconnects — all transparent to the caller's publish/subscribe code.

### Downstream Consumers

This repository has no recorded upstream dependencies on other Flamingo/OpenFrame repositories — it is a foundational library. Per the organization's code graph, two repositories currently pin `async_nats`:

```mermaid
flowchart LR
  thisRepo["NATS Rust Client"]
  frontend["OpenFrame OSS Frontend"]
  lib["OpenFrame OSS Library"]
  lib -->|"cargo 0.53.1"| thisRepo
  frontend -->|"cargo"| thisRepo
```

Index coverage for this graph is **partial** — one additional repository is not currently visible to it — so the absence of other listed consumers does not mean no one else depends on this crate. Any public symbol in `async_nats` (notably `Client`, `ConnectOptions`, and `auth_url_callback`) is a cross-repository API surface; treat renames or removals accordingly.

## Quick Start

You will need Rust (the workspace pins `rust-version = "1.89.0"` for `async-nats`), a `nats-server` binary on your `$PATH`, and Git.

### 1. Install a Local NATS Server

```bash
# macOS
brew install nats-server
```

```bash
# Linux — adjust version/arch as needed
curl -L https://github.com/nats-io/nats-server/releases/download/v2.10.4/nats-server-v2.10.4-linux-amd64.tar.gz | tar xz
sudo mv nats-server-v2.10.4-linux-amd64/nats-server /usr/local/bin/
```

Start it in its own terminal (listens on `localhost:4222` by default):

```bash
nats-server
```

### 2. Clone This Fork and Build the Workspace

```bash
git clone https://github.com/flamingo-stack/nats.rs.git
cd nats.rs
cargo build --workspace
```

The workspace builds `async-nats` and `nats-server` by default; the legacy `nats` crate and its `nats_test_server` helper are excluded and must be built explicitly (`cargo build --manifest-path nats/Cargo.toml`).

### 3. Run a Bundled Example

With `nats-server` running in another terminal:

```bash
cd async-nats
cargo run --example docs_getting_started_subscribe
```

In a second terminal:

```bash
cd async-nats
cargo run --example docs_getting_started_publish
```

### Minimal Publish/Subscribe Example

```rust
use futures_util::StreamExt;

#[tokio::main]
async fn main() -> Result<(), async_nats::Error> {
    // Connect to a local NATS server.
    let client = async_nats::connect("nats://localhost:4222").await?;

    // Subscribe to a subject.
    let mut subscriber = client.subscribe("hello.world").await?;

    // Publish a message to that subject.
    client.publish("hello.world", "Hello, NATS!".into()).await?;
    client.flush().await?;

    // Receive it back.
    if let Some(message) = subscriber.next().await {
        println!("received: {:?}", message);
    }

    Ok(())
}
```

Add the dependency to your own crate's `Cargo.toml`:

```toml
[dependencies]
async-nats = "0.53.1"
tokio = { version = "1", features = ["full"] }
futures-util = "0.3"
```

### Verify With the Test Suite

```bash
cargo test --manifest-path async-nats/Cargo.toml
```

```bash
# Exercise a server-version feature gate
cargo test --manifest-path async-nats/Cargo.toml --features server_2_10
```

```bash
# Debug logging, including the JWT refresh path
RUST_LOG=async_nats=debug cargo test --manifest-path async-nats/Cargo.toml -- --nocapture
```

## Which Crate Should You Use?

| Crate | Status | Use It When |
|---|---|---|
| `async_nats` (`async-nats/`) | Actively developed | Any new Rust service — Tokio-based, idiomatic async API |
| `nats` (`nats/`) | Deprecated | Only for maintaining existing code that already depends on the synchronous client |
| `nats-server` (`nats-server/`) | Test helper | Spawning real `nats-server` processes inside your own tests/benches |
| `nats_test_server` (`nats/nats_test_server`) | Test helper | Fault-injection testing against the legacy `nats` crate |

## Documentation

📚 See the [Documentation](./docs/README.md) for comprehensive guides, including:

- [Introduction](./docs/getting-started/introduction.md), [Prerequisites](./docs/getting-started/prerequisites.md), [Quick Start](./docs/getting-started/quick-start.md), and [First Steps](./docs/getting-started/first-steps.md)
- [Architecture Overview](./docs/reference/architecture/overview.md) and [Ecosystem](./docs/reference/architecture/ecosystem.md)
- [Architecture Diagrams](./docs/diagrams/architecture/README.md)
- [Development Overview](./docs/development/README.md), [Development Architecture](./docs/development/architecture/README.md)
- [Environment Setup](./docs/development/setup/environment.md) and [Local Development](./docs/development/setup/local-development.md)
- [Contributing Guidelines](./docs/development/contributing/guidelines.md), [Testing](./docs/development/testing/README.md), and [Security](./docs/development/security/README.md)

## Community and Support

Flamingo does not use GitHub Issues or Discussions for this repository. Questions and community discussion happen on the OpenMSP Slack community — join at [openmsp.ai](https://www.openmsp.ai/) or via the [direct invite link](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA). Code changes are proposed directly as pull requests at [flamingo-stack/nats.rs](https://github.com/flamingo-stack/nats.rs/pulls).

---
<div align="center">
  Built with 💛 by the <a href="https://www.flamingo.run/about"><b>flamingo</b></a> team
</div>
