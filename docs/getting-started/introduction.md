
# Introduction

## What This Project Is

**nats.rs** is the Flamingo-maintained fork of the official Rust client for [NATS.io](https://nats.io), the lightweight, high-performance messaging system used throughout the OpenFrame platform. It publishes four cargo crates from a single workspace:

- **`async_nats`** (version 0.53.1) — the actively developed, Tokio-based asynchronous client. This is the crate OpenFrame services use.
- **`nats`** (version 0.26.0) — the legacy synchronous client, kept for compatibility but deprecated in favor of `async_nats`.
- **`nats-server`** (version 0.1.0) — a test-helper crate that spawns a real `nats-server` binary for integration tests and benchmarks.
- **`nats_test_server`** (version 0.3.0) — an intentionally buggy NATS server used to exercise fault-injection and error-handling paths in client tests.

`async_nats` gives Rust services an idiomatic API for Core NATS publish/subscribe, request/reply, JetStream persistence (streams and consumers), Key-Value and Object stores, and the Service API. Flamingo's distinguishing addition over the upstream project is an automatic **JWT token refresh callback** (`auth_url_callback`): when a connection is rejected with an `Authorization Violation`, the client can silently fetch a fresh JWT from the OpenFrame Auth API and reconnect, with no interruption visible to publishers or subscribers.

## Key Features and Benefits

- **Core NATS messaging** — publish/subscribe, request/reply, queue groups, and wildcard subject matching, all built on an async `Client` handle that is cheap to clone and share across tasks.
- **JetStream persistence** — streams, pull and push consumers, acknowledgment modes, message TTLs, mirrors/sources, and subject mapping/transforms, layered on top of the same `Client`.
- **Key-Value and Object stores** — higher-level JetStream-backed abstractions for simple state and blob storage (`async-nats/src/jetstream/kv/`, `async-nats/src/jetstream/object_store/`).
- **Service API** — a structured way to expose request/reply endpoints as discoverable services (`async-nats/src/service/`).
- **Automatic JWT refresh** — the `auth_url_callback` on `ConnectOptions` lets a connecting client recover from an expired JWT by calling back into an auth service and reconnecting transparently, a Flamingo-specific addition over upstream NATS clients.
- **Pluggable TLS and transport** — TCP, TLS (via `rustls`), and WebSocket transports, with feature-gated crypto backends (`ring` or `aws-lc-rs`) and optional native root-certificate trust.
- **Feature-gated server compatibility** — functionality that depends on a minimum NATS Server version is gated behind `server_2_10`, `server_2_11`, `server_2_12`, and `server_2_14` feature flags, so a build only requires the server capabilities it actually uses.

## Target Audience

This repository is for:

- **OpenFrame platform engineers** building Rust services or desktop components that need to publish, subscribe, or process JetStream streams on the OpenFrame messaging backbone.
- **Contributors to downstream OpenFrame repositories** — notably OpenFrame OSS Library and OpenFrame OSS Frontend, both of which pin `async_nats` directly — who need to understand the client API they depend on before proposing a change here.
- **Anyone integrating a Rust application with a NATS deployment** who wants an async, Tokio-native client with JetStream, KV, Object Store, and Service API support.

> Any public symbol in `async_nats` — notably `Client`, `ConnectOptions`, and `auth_url_callback` — is a cross-repository API surface. Treat renames or removals as changes that affect every consumer, not just this repository.

## Quick Overview

```mermaid
flowchart LR
    App["OpenFrame Service or User Application"]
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

This repository has no recorded upstream dependencies in the organization's code graph: it is a foundational library. Two repositories currently pin it as a dependency:

```mermaid
flowchart LR
  thisRepo["NATS Rust Client"]
  frontend["OpenFrame OSS Frontend"]
  lib["OpenFrame OSS Library"]
  lib -->|"cargo 0.53.1"| thisRepo
  frontend -->|"cargo"| thisRepo
```

Coverage of this graph is partial — one additional repository is not currently visible to the index — so the absence of a consumer here is not proof that no one else depends on these crates.

## A Minimal Example

The following is adapted from `async-nats/examples/docs_getting_started_publish.rs`-style usage patterns found in this repository's example suite — connect to a server and publish a message with `async_nats`:

```rust
#[tokio::main]
async fn main() -> Result<(), async_nats::Error> {
    let client = async_nats::connect("nats://localhost:4222").await?;
    client.publish("greet.joe", "hello".into()).await?;
    Ok(())
}
```

The `async-nats/examples/` directory contains many more runnable examples covering core pub/sub, JetStream (streams, consumers, pull/push, mirrors, subject mapping), Key-Value, queue groups, and request/reply.

## Where to Go Next

- [Prerequisites](./prerequisites.md) — what you need installed before building this workspace.
- [Quick Start](./quick-start.md) — get a client connected and sending messages.
- [First Steps](./first-steps.md) — a guided walkthrough of the basic APIs.
- [Development Environment Setup](../development/setup/environment.md) and [Local Development](../development/setup/local-development.md) — setting up a working copy of this repository.
- [Development Overview](../development/README.md), [Architecture](../development/architecture/README.md), and the [Architecture Diagrams](../diagrams/architecture/README.md) — how the crate is structured internally.
- [Reference Architecture Overview](../reference/architecture/overview.md) and [Ecosystem](../reference/architecture/ecosystem.md) — how this repository fits into the wider OpenFrame/Flamingo system.
- [Contributing Guidelines](../development/contributing/guidelines.md), [Testing](../development/testing/README.md), and [Security](../development/security/README.md) — process for proposing and validating changes.

## Community and Support

Flamingo does not use GitHub Issues or Discussions on this repository. Questions and community discussion happen on the OpenMSP Slack community, joinable at [openmsp.ai](https://www.openmsp.ai/). Code changes are proposed directly as pull requests at [flamingo-stack/nats.rs](https://github.com/flamingo-stack/nats.rs/pulls).

## License

This repository ships a root `LICENSE` file naming the **Apache License, Version 2.0**, under which the `async-nats`, `nats-server`, `nats`, and `nats_test_server` crates are each individually licensed per their respective `Cargo.toml` manifests (`license = "Apache-2.0"`).

> The repository also contains a separate `LICENSE.md` describing "The Flamingo AI Unified License v1.0", which governs other Flamingo AI products (OpenFrame, OpenMSP, the Flamingo Website) more broadly. For the code in this repository specifically, the crate manifests and the root `LICENSE` file designate the Apache License, Version 2.0.
