
# Quick Start

This Quick Start gets you from zero to a running publish/subscribe exchange with `async_nats`, the actively maintained async Rust client published by this repository (`flamingo-stack/nats.rs`), in about five minutes.

> **Note**
> This repository publishes library crates, not a deployable application. "Running" it means building the workspace and executing an example against a local NATS server, or depending on `async_nats` from your own Rust project.

## Before You Start

You will need:

- Rust (the workspace pins `rust-version = "1.89.0"` for `async-nats` in `async-nats/Cargo.toml`)
- A `nats-server` binary reachable on your `$PATH` for running examples and tests
- Git, to clone the repository

For a deeper walkthrough of environment setup, see [Prerequisites](./prerequisites.md) and [Environment Setup](../development/setup/environment.md).

## TL;DR: 5-Minute Setup

### 1. Install a Local NATS Server

Examples and tests connect to a real `nats-server` process, so install one first.

On macOS:

```bash
brew install nats-server
```

On Linux (adjust version/architecture as needed):

```bash
curl -L https://github.com/nats-io/nats-server/releases/download/v2.10.4/nats-server-v2.10.4-linux-amd64.tar.gz | tar xz
sudo mv nats-server-v2.10.4-linux-amd64/nats-server /usr/local/bin/
```

Start it in its own terminal with defaults (listens on `localhost:4222`):

```bash
nats-server
```

### 2. Clone This Fork and Build the Workspace

```bash
git clone https://github.com/flamingo-stack/nats.rs.git
cd nats.rs
cargo build --workspace
```

The workspace (`Cargo.toml`) builds the `async-nats` and `nats-server` crates by default; the legacy `nats` crate and its `nats_test_server` helper are excluded from the default workspace members but still build on their own, from `nats/Cargo.toml`.

### 3. Run a Bundled Example

With `nats-server` running in another terminal, run the subscriber example first, then the publisher:

```bash
cd async-nats
cargo run --example docs_getting_started_subscribe
```

In a second terminal:

```bash
cd async-nats
cargo run --example docs_getting_started_publish
```

That is the whole loop: build the workspace, start a server, run the examples.

## Basic "Hello World" Example

If you want to see the shape of the code before running anything, here is the minimal publish/subscribe pattern used throughout `async-nats/examples/`, based on the same connection call used across the examples (`async_nats::connect`, see `async-nats/examples/docs_learn_core_nats_publish_subscribe_publish.rs` and the sibling `_subscribe.rs` file):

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

This mirrors the pattern in `async-nats/src/client.rs`, where `Client::publish` and `Client::subscribe` are the two core entry points, and `async_nats::connect` (used in every example) is the top-level constructor documented in `async-nats/src/lib.rs`.

If you add this to a new binary crate, declare the dependency in its `Cargo.toml`:

```toml
[dependencies]
async-nats = "0.53.1"
tokio = { version = "1", features = ["full"] }
futures-util = "0.3"
```

## Expected Output

Running the getting-started publish/subscribe pair (or the inline example above) against a local `nats-server` produces output similar to:

```text
received: Message { subject: "hello.world", payload: b"Hello, NATS!", .. }
```

The exact `Debug` formatting of `Message` includes additional fields (reply subject, headers, status), but the payload bytes and subject are what confirm the round trip worked. If you instead see a connection error, double-check that `nats-server` is running and listening on `localhost:4222` — `async_nats::connect` defaults to that address when no other URL is given.

For a queue-group variant (several subscribers sharing the load), see `async-nats/examples/docs_queue_groups_basic.rs`; for request/reply, see `async-nats/examples/docs_request_reply_basic.rs`.

## Verifying With the Test Suite

To confirm your toolchain and `nats-server` installation are both wired up correctly, run the `async-nats` integration tests (they spawn their own `nats-server` processes via the `nats-server` helper crate):

```bash
cargo test --manifest-path async-nats/Cargo.toml
```

To exercise server-version-gated behavior:

```bash
cargo test --manifest-path async-nats/Cargo.toml --features server_2_10
```

To see protocol-level traces while debugging:

```bash
RUST_LOG=async_nats=debug cargo test --manifest-path async-nats/Cargo.toml -- --nocapture
```

## Understanding What You Just Built

`async_nats::connect` returns a cloneable `Client` (`async-nats/src/client.rs`) backed by a `Connector`/`Connection` pair that owns the actual socket and reconnect loop (`async-nats/src/connector.rs`, `async-nats/src/connection.rs`). Everything else — JetStream, Key-Value, Object Store, the Service API — is layered on top of that same `Client` via `ConnectOptions` (`async-nats/src/options.rs`). If you only needed Core NATS pub/sub, the example above is already feature-complete; JetStream needs the `jetstream` feature (enabled by default) and a call to `async_nats::jetstream::new(client)`, shown in `async-nats/examples/docs_learn_jetstream_your_first_stream_create.rs`.

A fork-specific addition on top of upstream NATS Rust is the `auth_url_callback` option on `ConnectOptions`: it lets a client silently fetch a fresh JWT from the OpenFrame Auth API and reconnect whenever the server reports an `Authorization Violation`, without interrupting publishers or subscribers. See [Architecture Overview](../reference/architecture/overview.md) for the full sequence diagram of that flow.

## Which Crate Should You Use?

| Crate | Status | Use it when |
|---|---|---|
| `async_nats` (`async-nats/`) | Actively developed | Any new Rust service — Tokio-based, idiomatic async API |
| `nats` (`nats/`) | Deprecated | Only for maintaining existing code that already depends on the synchronous client |
| `nats-server` (`nats-server/`) | Test helper | Spawning real `nats-server` processes inside your own tests/benches |
| `nats_test_server` (`nats/nats_test_server/`) | Test helper | Fault-injection testing against the legacy `nats` crate |

This Quick Start, and the rest of the documentation set, focuses on `async_nats`.

## Next Steps

- Walk through [First Steps](./first-steps.md) for a more guided tour of the library's core concepts.
- Read the [Architecture Overview](../reference/architecture/overview.md) to understand the `Client` / `ConnectOptions` / `Connector` layering and the JWT-refresh flow unique to this fork.
- Check the [Ecosystem](../reference/architecture/ecosystem.md) page to see which other Flamingo repositories (OpenFrame OSS Frontend, OpenFrame OSS Library) consume `async_nats` and at which pinned version — useful context before changing any public API.
- Set up a full development environment with [Environment Setup](../development/setup/environment.md) and [Local Development](../development/setup/local-development.md).
- Review [Testing](../development/testing/README.md) before adding new examples or tests of your own.
- Read [Contributing Guidelines](../development/contributing/guidelines.md) if you plan to submit a pull request — this repository does not use GitHub Issues or Discussions; community discussion happens on the OpenMSP Slack, and changes go straight to [pull requests](https://github.com/flamingo-stack/nats.rs/pulls).
- Browse [Architecture Diagrams](../diagrams/architecture/README.md) for the rendered component and sequence diagrams referenced above.
