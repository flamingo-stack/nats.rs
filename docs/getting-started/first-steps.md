## First Steps

You have cloned or added the Flamingo fork of the NATS Rust client. This page walks through the first things to do right after that, the configuration choices worth making up front, a tour of the crate's key features, and where to ask for help. It assumes you have already read [Introduction](./introduction.md), checked [Prerequisites](./prerequisites.md), and worked through [Quick Start](./quick-start.md) to get a message published and received.

> This repository (`flamingo-stack/nats.rs`) is a **library**, not a standalone service. There is no server to start, no web UI to log into, and no end-user CLI it ships. "Installation" means adding one of its crates as a Cargo dependency; "first steps" means wiring it correctly into a Rust binary or service that talks to a NATS server.

### What You Are Working With

The workspace defined in `Cargo.toml` publishes four cargo artifacts:

| Ecosystem | Artifact | Version | Status |
|---|---|---|---|
| cargo | `async_nats` | 0.53.1 | Actively developed, recommended |
| cargo | `nats` | 0.26.0 | Deprecated synchronous client |
| cargo | `nats_server` | 0.1.0 | Test-helper, spawns a real `nats-server` process |
| cargo | `nats_test_server` | 0.3.0 | Intentionally buggy test server for fault-injection tests |

Unless you are maintaining legacy code against the `nats` crate, you want `async_nats`. The rest of this document focuses on it.

---

## First 5 Things to Do after Installation

### 1. Add `async-nats` to Your `Cargo.toml`

Point your project at the published `async_nats` crate (or, if you are developing inside this workspace, at the local `async-nats` member). The crate's own manifest, `async-nats/Cargo.toml`, declares the package name `async_nats` at version `0.53.1` with `rust-version = "1.89.0"` — make sure your toolchain meets that minimum.

```toml
[dependencies]
async-nats = "0.53.1"
tokio = { version = "1", features = ["full"] }
```

### 2. Confirm a NATS Server Is Reachable

`async-nats` is a client: it needs a running NATS server to connect to. The reference architecture documents this as the `NATS Server` node that every `Connection` ultimately talks to (see [Architecture Overview](../reference/architecture/overview.md)). For local development, install a `nats-server` binary:

```bash
# macOS
brew install nats-server
```

```bash
# Linux — adjust version/arch as needed
curl -L https://github.com/nats-io/nats-server/releases/download/v2.10.4/nats-server-v2.10.4-linux-amd64.tar.gz | tar xz
sudo mv nats-server-v2.10.4-linux-amd64/nats-server /usr/local/bin/
```

If you are working inside this repository's own test/bench suite rather than as a downstream consumer, the `nats-server` crate (`nats-server/src/lib.rs`) spawns a real `nats-server` process for you via helpers like `run_basic_server()` and `run_server()` — you do not need to start one by hand for `cargo test`.

### 3. Make Your First Connection

Start from the smallest possible example. `async-nats/examples/docs_getting_started_publish.rs` and `async-nats/examples/docs_getting_started_subscribe.rs` are the canonical starting points shipped in this repository — read them before writing your own connection code. A minimal connect call looks like:

```rust
#[tokio::main]
async fn main() -> Result<(), async_nats::Error> {
    let client = async_nats::connect("nats://localhost:4222").await?;
    client.publish("foo", "data".into()).await?;
    Ok(())
}
```

### 4. Decide Which Cargo Features You Need

`async-nats/Cargo.toml` enables a broad default feature set: `server_2_10`, `server_2_11`, `server_2_12`, `server_2_14`, `service`, `ring`, `jetstream`, `nkeys`, `crypto`, `object-store`, `kv`, `websockets`, `nuid`, `native-certs`. Trimming unused features with `default-features = false` and an explicit `features = [...]` list keeps compile times and the dependency tree smaller — decide this before you write application code, not after.

### 5. Build and Run the Workspace Tests (If Working inside This Repository)

If you cloned this repository directly rather than consuming the published crate, verify your setup by building the workspace and running the `async-nats` test suite (this requires `nats-server` on your `$PATH`, per step 2):

```bash
# Build the whole workspace
cargo build --workspace
```

```bash
# Run the full async-nats test suite
cargo test --manifest-path async-nats/Cargo.toml
```

For local setup details and environment prerequisites specific to contributing to this repository, see [Environment Setup](../development/setup/environment.md) and [Local Development](../development/setup/local-development.md).

---

## Common Initial Configuration

All connection configuration goes through the `ConnectOptions` builder (`async-nats/src/options.rs`), which `async_nats::connect` uses under the covers. The handle it produces is a cloneable `Client` (`async-nats/src/client.rs`) that you can share across tasks cheaply.

### Authentication

`Auth` (`async-nats/src/auth.rs`) holds whichever credential type you configure: JWT, NKey, username/password, token, or a signature callback used during the CONNECT handshake. `.creds` files are parsed by `async-nats/src/auth_utils.rs` into a JWT + NKey pair via the `nkeys` crate — enable the `nkeys` Cargo feature to use them.

> **Flamingo-specific addition:** this fork adds an `auth_url_callback` option on `ConnectOptions` that is not in upstream NATS. When the server reports an `Authorization Violation`, the `Connector` (`async-nats/src/connector.rs`) invokes this async callback to fetch a fresh JWT from the OpenFrame Auth API, updates `options.auth.jwt`, and reconnects — all without the caller's publish/subscribe code observing an error. If your service runs behind OpenFrame's Auth API, configuring `auth_url_callback` during setup avoids silent authentication outages down the line.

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
    Server-->>Connector: ERR Authorization Violation
    Connector->>Connector: handle_auth_error
    Connector->>OFAuth: invoke auth_url_callback
    OFAuth-->>Connector: fresh JWT
    Connector->>Connector: update options.auth.jwt
    Connector->>Server: reconnect with new JWT
    Server-->>Connector: OK
    Connector-->>Client: connection restored
    Client-->>App: publish or subscribe resumes transparently
```

### TLS

Certificate and key loading, and `rustls::ClientConfig` construction, live in `async-nats/src/tls.rs`. Enable the `native-certs` feature (on by default) to trust the platform's root certificate store automatically; without it you must call the explicit root-certificate configuration on `ConnectOptions` yourself. Choose your SHA-256 backend with the `ring` (default) or `aws-lc-rs` feature — `async-nats/src/crypto.rs` abstracts over whichever one you pick, and `aws-lc-rs` is the FIPS-compatible path (see the `fips` feature, which also forwards to `tokio-websockets`' handshake digest).

### Reconnect Behavior

`ConnectOptions` also configures reconnect policy and the server pool used by `Connector`. If you have multiple NATS servers, configure the pool here rather than hand-rolling your own failover logic — the `Connector` already manages the reconnect/backoff loop and plain/TLS/WebSocket socket setup for you.

### DateTime and Duration Representation

Two configuration-adjacent choices affect wire compatibility and should be made consciously, not left to default:

- **DateTime backend** — `async-nats/src/datetime.rs` aliases `DateTime` to `time::OffsetDateTime` by default, or to `chrono::DateTime<Utc>` if you enable the `chrono` Cargo feature. Feature unification means enabling `chrono` anywhere in your dependency graph selects it for your *entire* build, so decide this once at the workspace level.
- **ID generation** — `async-nats/src/id_generator.rs` uses NUID by default (the `nuid` feature, on by default) for inbox subjects and object-store nonces, falling back to `rand`-based alphanumeric IDs if you disable it.

### Server-Version Feature Gates

If you are running against an older NATS server, be aware that server-version-dependent API surface in this crate is gated behind `server_2_10`, `server_2_11`, `server_2_12`, and `server_2_14` Cargo features (all on by default). This is an enforced convention in this repository (rules `NATSRS-006`, `NATSRS-007-2`, `NATSRS-007-3`): any field or method requiring a minimum server version is compiled conditionally behind the matching flag. If you must support an older server, disable default features and pin only the `server_2_NN` flags your deployment actually supports.

---

## Exploring Key Features

The `async-nats/examples/` directory is the fastest way to explore what the client can do — every example below exists in the repository and can be run directly with `cargo run --example <name>` from inside `async-nats/`.

### Core NATS Pub/Sub

Publish/subscribe, request/reply, queue groups and wildcard subjects are the foundation. Representative examples:

- `async-nats/examples/docs_learn_core_nats_publish_subscribe_publish.rs` / `..._subscribe.rs` — basic pub/sub
- `async-nats/examples/docs_learn_core_nats_request_reply_request.rs`, `..._respond.rs`, `..._replies.rs` — request/reply patterns
- `async-nats/examples/docs_learn_core_nats_queue_groups_queue_subscribe.rs` — load-balanced consumers in a queue group
- `async-nats/examples/docs_learn_core_nats_subjects_and_wildcards_wildcard_single.rs` / `..._wildcard_multi.rs` — `*` and `>` wildcard matching
- `async-nats/examples/docs_learn_core_nats_scatter_gather_provider.rs` / `..._gather.rs` — scatter/gather over multiple responders
- `async-nats/examples/pub.rs`, `async-nats/examples/sub.rs`, `async-nats/examples/multiple_subs.rs` — bare-bones starting points
- `async-nats/examples/local_address.rs` — binding a specific local address for outbound connections

The core types backing all of this are `Message`/`OutboundMessage` (`async-nats/src/message.rs`), `HeaderMap` (`async-nats/src/header.rs`), and `Subject` (`async-nats/src/subject.rs`), a UTF-8-validated, zero-copy, `Bytes`-backed subject type with wildcard validation.

### JetStream (Persistence)

JetStream is NATS's persistence layer, built as a context on top of the same `Client`. Start with:

- `async-nats/examples/docs_learn_jetstream_your_first_stream_create.rs` and `..._info.rs` — creating and inspecting a stream
- `async-nats/examples/docs_learn_jetstream_your_first_consumer_create.rs`, `..._next.rs`, `..._pull_and_ack.rs`, `..._double_ack.rs` — consumer basics
- `async-nats/examples/docs_learn_jetstream_pull_consumers_fetch_batch.rs`, `..._consume_continuous.rs`, `..._empty_fetch.rs` — pull consumer patterns
- `async-nats/examples/docs_learn_jetstream_publishing_pub_ack.rs`, `..._sync.rs`, `..._dedup.rs`, `..._confirm_stored.rs` — publish acknowledgment and deduplication
- `async-nats/examples/docs_learn_jetstream_shaping_the_stream_set_limits.rs`, `..._discard_new.rs`, `..._per_subject_limit.rs` — capping stream growth with age, byte, message-count and per-subject limits
- `async-nats/examples/docs_learn_jetstream_acknowledgment_nak_with_delay.rs`, `..._term_poison.rs`, `..._watch_max_deliveries.rs` — ack/nak/term semantics
- `async-nats/examples/docs_learn_jetstream_worker_pool_worker.rs`, `..._max_pending.rs`, `..._redelivery_count.rs` — worker-pool consumption
- `async-nats/examples/docs_learn_jetstream_mirrors_and_sources_create_mirror.rs`, `..._create_source.rs`, `..._mirror_lag.rs` — stream mirrors and sources
- `async-nats/examples/docs_learn_jetstream_get_direct_enable.rs`, `..._direct_read.rs`, `..._by_sequence.rs`, `..._last_for_subject.rs` — direct get (`allow_direct`)
- `async-nats/examples/docs_learn_jetstream_subject_mapping_transform.rs`, `..._republish.rs` — subject transforms and republishing
- `async-nats/examples/docs_learn_jetstream_message_ttl_publish_with_ttl.rs` — per-message TTL
- `async-nats/examples/jetstream_pull.rs`, `async-nats/examples/jetstream_push.rs` — push vs. pull consumer basics

The core module is `async-nats/src/jetstream/mod.rs`, with `context.rs` (the `Context` you get from `jetstream::new(client)`), `stream.rs`, `consumer/pull.rs` and `consumer/push.rs`, `message.rs`, `publish.rs`, and `account.rs`.

> Note how shaping a stream (example above) works: fetch the current `stream::Config` off `stream.info()`, mutate the fields you want to change, and call `update_stream` — existing messages already stored are left alone unless the discard policy forces otherwise.

### Key-Value Store

Built on JetStream, in `async-nats/src/jetstream/kv/mod.rs` and `bucket.rs`. See `async-nats/examples/kv.rs` for a runnable example, and `async-nats/tests/kv_tests.rs` for broader usage patterns. Requires the `kv` Cargo feature (on by default, which implies `jetstream`).

### Object Store

Also JetStream-backed, in `async-nats/src/jetstream/object_store/mod.rs`. Requires the `object-store` feature (implies `jetstream` and `crypto`). See `async-nats/tests/object_store.rs`.

### Request/Reply in Depth

Beyond the basic examples above, `async-nats/examples/docs_request_reply_timeout.rs`, `..._no_responders.rs`, `..._multiple_responders.rs`, and `..._headers.rs` cover the edge cases you will hit in production: timeouts, no-responder detection, racing multiple responders, and attaching headers to a request.

### Queue Groups in Depth

`async-nats/examples/docs_queue_groups_dynamic_scaling.rs` and `..._mixed_subscribers.rs` show how queue-group membership can change at runtime and how plain subscribers can coexist with queue subscribers on the same subject.

### Service API

The Service API (the `$SRV` subject prefix) lets you expose a structured, discoverable service over NATS. It lives in `async-nats/src/service/mod.rs`, `endpoint.rs` and `error.rs`, and is gated behind the `service` Cargo feature. See `async-nats/tests/service_tests.rs` for usage.

### Benchmarks

If you want to understand throughput characteristics before committing to a design, `async-nats/benches/core_nats.rs` and `async-nats/benches/jetstream.rs` (wired together by `async-nats/benches/main.rs` via Criterion) benchmark publish/subscribe/request throughput and JetStream sync vs. async publish.

```bash
# Run benchmarks (from the async-nats crate)
cargo bench --manifest-path async-nats/Cargo.toml
```

For a broader map of how these modules relate to each other, see the diagrams at [Architecture Diagrams](../diagrams/architecture/README.md) and the full write-up at [Architecture Overview](../reference/architecture/overview.md).

---

## How This Fits the Wider OpenFrame Ecosystem

This crate is a foundational library: the ecosystem graph records no upstream dependencies on other Flamingo/OpenFrame repositories, but two repositories are confirmed downstream consumers of `async_nats`:

| Repository | Pinned Version |
|---|---|
| OpenFrame OSS Frontend | unversioned (`cargo` edge) |
| OpenFrame OSS Library | 0.53.1 |

Index coverage for this graph is **partial** — one additional repository is not currently visible to it — so the absence of other listed consumers here does not mean no one else depends on this crate. If you are changing a public symbol such as `Client`, `ConnectOptions`, or `auth_url_callback`, treat it as a cross-repository API surface. See [Ecosystem](../reference/architecture/ecosystem.md) for the full graph.

```mermaid
flowchart LR
    Frontend["OpenFrame OSS Frontend"] -->|cargo| NatsRs["NATS Rust Client"]
    Lib["OpenFrame OSS Library"] -->|"cargo 0.53.1"| NatsRs["NATS Rust Client"]
```

---

## Where to Get Help

This repository does not use GitHub Issues or GitHub Discussions. For questions, setup problems, or to discuss a change before opening a pull request, use the OpenMSP Slack community:

- Join at [openmsp.ai](https://www.openmsp.ai/)
- Or via the direct invite: [join.slack.com/t/openmsp](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA)

Code changes are proposed as pull requests directly against [flamingo-stack/nats.rs](https://github.com/flamingo-stack/nats.rs/pulls). Before contributing, read the active code-review rules this repository enforces on Rust sources: every file under `async-nats/src/` must carry the Apache-2.0 header, public errors must use the crate's generic `Error<Kind>` wrapper rather than ad-hoc error types, and `RUSTFLAGS=-D warnings` plus `clippy --deny clippy::all` are enforced in CI, so a PR that compiles with warnings will fail. See [Contributing Guidelines](../development/contributing/guidelines.md), [Security](../development/security/README.md), and [Testing](../development/testing/README.md) for the full expectations before you submit changes, and [Development](../development/README.md) for the broader contributor overview.

If you got this far by following [Quick Start](./quick-start.md), the natural next move is to pick the feature area above that matches what you are building — Core NATS pub/sub, JetStream persistence, Key-Value, Object Store, or the Service API — and work through its examples directly in `async-nats/examples/`.
