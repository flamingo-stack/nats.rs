## Overview

This is the development hub for `nats.rs`, the Flamingo-maintained fork of the Rust client for the [NATS.io](https://nats.io) messaging system (upstream: `flamingo-stack/nats.rs`). The repository is a **library** workspace: it publishes four cargo artifacts — the actively developed async client `async_nats` (0.53.1), the deprecated synchronous client `nats` (0.26.0), and two test-helper crates, `nats_server` (0.1.0) and `nats_test_server` (0.3.0).

Unlike a typical application repository, there is no frontend, backend server, or container stack to stand up. Development here means building and testing Rust crates against a real `nats-server` binary, understanding the `ConnectOptions` → `Connector` → `Connection` → `Client` flow, and respecting the fork's signature addition: the `auth_url_callback` JWT-refresh mechanism that lets a connecting client silently fetch a fresh JWT from the OpenFrame Auth API on an `Authorization Violation` and reconnect without interrupting publishers or subscribers.

This page is the entry point into every other development guide. Use it to figure out which document answers your question before diving into source files directly.

> **Note:** This repository does not use GitHub Issues or Discussions. Questions, proposals and community discussion happen on the [OpenMSP Slack community](https://www.openmsp.ai/) ([join link](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA)). Code changes go through pull requests directly at [flamingo-stack/nats.rs/pulls](https://github.com/flamingo-stack/nats.rs/pulls).

## Who This Repository Serves

Per the repository ecosystem graph, `nats.rs` publishes `async_nats` and is consumed as a cargo dependency by two downstream repositories:

| Consumer | Pinned Version | Edge |
|---|---|---|
| [OpenFrame OSS Frontend](https://github.com/flamingo-stack/openframe-oss-frontend) | n/a (unversioned pin) | cargo |
| [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) | 0.53.1 | cargo |

Index coverage for this graph is **partial** — one repository is not currently visible to it — so the absence of a third consumer in this table is not proof that none exists. Treat any public symbol in `async-nats/src/**` (especially `Client`, `ConnectOptions`, and `auth_url_callback`) as a cross-repository API surface: renaming or removing one affects code you cannot see from inside this repository alone.

```mermaid
flowchart LR
    nats_rs["NATS Rust Client (this repo)"]
    frontend["OpenFrame OSS Frontend"]
    lib["OpenFrame OSS Library"]
    lib -->|"cargo 0.53.1"| nats_rs
    frontend -->|"cargo"| nats_rs
```

## What Lives in This Workspace

The Cargo workspace root (`Cargo.toml`) declares two members, `async-nats` and `nats-server`, while explicitly excluding `nats` and `nats/nats_test_server` (those two build independently with their own lockfiles):

| Crate | Path | Role |
|---|---|---|
| `async_nats` | `async-nats/` | Primary, actively developed async client (Tokio-based) |
| `nats-server` | `nats-server/` | Test-helper crate that spawns a real `nats-server` process for integration tests and benches |
| `nats` | `nats/` | Legacy synchronous client — deprecated, excluded from the main workspace |
| `nats_test_server` | `nats/nats_test_server/` | Intentionally buggy test server for fault-injection testing |

## Development Documentation Map

Each linked document below covers one stage of the development workflow, from first environment setup through contributing a change.

| Document | What It Covers |
|---|---|
| [Environment Setup](./setup/environment.md) | Toolchain, feature flags, and environment variables needed before building |
| [Local Development](./setup/local-development.md) | Running a local `nats-server`, building the workspace, iterating on a crate |
| [Architecture](./architecture/README.md) | How `ConnectOptions`, `Connector`, `Connection` and `Client` fit together, including the JWT-refresh path |
| [Contributing Guidelines](./contributing/guidelines.md) | Code rules enforced on this repository, PR expectations, commit conventions |
| [Testing](./testing/README.md) | Running the `async-nats` test suite, feature-gated test runs, benches |
| [Security](./security/README.md) | TLS, auth mechanisms, and the JWT-refresh callback's security model |

For a broader view of the system this crate fits into, see the [Architecture Overview](../reference/architecture/overview.md) and the [Ecosystem Graph](../reference/architecture/ecosystem.md), plus the [Architecture Diagrams](../diagrams/architecture/README.md) directory for the standalone Mermaid sources.

If you have not yet set up a working copy of this repository, start with [Prerequisites](../getting-started/prerequisites.md), the [Quick Start](../getting-started/quick-start.md), [First Steps](../getting-started/first-steps.md), and the [Introduction](../getting-started/introduction.md) before returning here.

## Quick Navigation Guide

Use this table to jump straight to the task you are trying to do:

| I Want To... | Go To |
|---|---|
| Install the right Rust toolchain and a local `nats-server` binary | [Environment Setup](./setup/environment.md) |
| Clone the repo and build the workspace for the first time | [Local Development](./setup/local-development.md) |
| Understand the `Client` / `ConnectOptions` / `Connector` relationship | [Architecture](./architecture/README.md) |
| Learn the JWT auto-refresh flow (`auth_url_callback`) | [Architecture](./architecture/README.md) and [Security](./security/README.md) |
| Know which code rules (e.g. error types, feature gating) are enforced before opening a PR | [Contributing Guidelines](./contributing/guidelines.md) |
| Run the `async-nats` test suite or benches | [Testing](./testing/README.md) |
| Understand TLS/auth options and how secrets flow through the client | [Security](./security/README.md) |

## Minimal Build Commands

These commands come directly from the workspace manifests and are the fastest way to confirm your environment is working; full detail lives in [Environment Setup](./setup/environment.md) and [Local Development](./setup/local-development.md).

```bash
git clone https://github.com/flamingo-stack/nats.rs.git
cd nats.rs
cargo build --workspace
```

```bash
# Run the async-nats test suite (requires nats-server on $PATH)
cargo test --manifest-path async-nats/Cargo.toml
```

## A Note on Code Rules

This repository enforces a set of active code-review rules scoped mainly to `async-nats/src/**/*.rs` and `nats/src/**/*.rs` — for example, every public error type must wrap the generic `Error<Kind>` type from `async-nats/src/error.rs` paired with a dedicated `*ErrorKind` enum, `Duration` and `OffsetDateTime` fields in serializable structs must use the `serde_nanos` and `time::serde::rfc3339` adapters respectively, and any API depending on a minimum NATS server version must be gated behind the matching `server_2_NN` Cargo feature. The full, current set is detailed in [Contributing Guidelines](./contributing/guidelines.md); read it before opening a pull request that touches `async-nats/src`.

## Where to Ask Questions

Because this project does not use GitHub Issues or Discussions, use the [OpenMSP Slack community](https://www.openmsp.ai/) for development questions, design discussion, or help getting your environment working. Pull requests are the only supported channel for proposing code changes, at [flamingo-stack/nats.rs/pulls](https://github.com/flamingo-stack/nats.rs/pulls).
