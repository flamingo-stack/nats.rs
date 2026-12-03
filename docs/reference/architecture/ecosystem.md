# Ecosystem: NATS Rust Client

> Generated from the repository graph by the flamingo documentation pipeline. Do not edit by hand: it is rebuilt from the manifests and sources on every merge.

## Role

NATS Rust Client is a **library** (bash, rust).

## Published artifacts

| Ecosystem | Artifact | Version |
|---|---|---|
| cargo | `async_nats` | 0.53.1 |
| cargo | `nats_server` | 0.1.0 |
| cargo | `nats` | 0.26.0 |
| cargo | `nats_test_server` | 0.3.0 |

## Upstream dependencies

None recorded.

## Downstream consumers

| Repository | Artifact | Pinned version | Edge |
|---|---|---|---|
| [OpenFrame OSS Frontend](https://github.com/flamingo-stack/openframe-oss-frontend) | `async_nats` | n/a | cargo |
| [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) | `async_nats` | 0.53.1 | cargo |

A public symbol in this repository may be used by any consumer above. Removing or renaming one is a cross-repository change.

## Graph

```mermaid
flowchart LR
  r_c4894568bcce4be89f8df71c["NATS Rust Client"]
  r_3d64a44c28ad44118397f9a9["OpenFrame OSS Frontend"]
  r_01d21e68fc3743ce874eef90["OpenFrame OSS Library"]
  r_01d21e68fc3743ce874eef90 -->|"cargo 0.53.1"| r_c4894568bcce4be89f8df71c
  r_3d64a44c28ad44118397f9a9 -->|"npm https://pkg.pr.new/flamingo-stack/openframe-oss-lib/@flamingo-stack/openframe-frontend-core@0.0.977"| r_01d21e68fc3743ce874eef90
  r_3d64a44c28ad44118397f9a9 -->|"cargo"| r_c4894568bcce4be89f8df71c
  class r_c4894568bcce4be89f8df71c roleLibrary
  class r_3d64a44c28ad44118397f9a9 roleApp
  class r_01d21e68fc3743ce874eef90 roleLibrary
  classDef roleLibrary stroke-width:2px
  classDef roleService stroke-width:2px
  classDef roleApp stroke-width:2px
  classDef roleInfra stroke-dasharray:4 2
  classDef roleFork stroke-dasharray:2 2
  classDef roleUnknown stroke-dasharray:1 3
  classDef stateStale stroke-dasharray:6 3,stroke-width:3px
  classDef stateMissing stroke-dasharray:2 4,stroke-width:1px
```

## Index state

- Snapshot: `6945aea2c523` on `main`, indexed 2026-12-02T18:56:18.383+00:00
- Coverage: partial (some repositories have no fresh graph, so an empty consumer list proves nothing about them)
- Not indexed: 1 repository not visible to this repository
