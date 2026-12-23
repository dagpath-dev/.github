# Dagpath

**Open source, offline-first project management built on task dependency graphs.**

Dagpath models work as a directed acyclic graph (DAG) and shows you the critical path: the chain of tasks that decides when you really finish. It runs on your own machine, works without a connection, and syncs when you are back online.

## What it is

- **Graph first.** Tasks and their dependencies are the core model. The critical path, difficulty and forecasts are computed from it.
- **Offline-first.** Every device keeps a full local database and syncs changes with conflict-safe rules.
- **Self-hosted.** One server you run yourself (a single jar plus PostgreSQL). No account in anyone's cloud.
- **Open source.** Everything is open under Apache-2.0.

## Repositories

| Repository | What it holds |
|---|---|
| [`dagpath-server`](https://github.com/dagpath-dev/dagpath-server) | Java / Spring Boot server, PostgreSQL, sync API |
| `dagpath-core` | Dart package shared by the apps: models, local database, sync adapter |
| `dagpath-desktop` | Flutter app for Windows, Linux and macOS |

Repositories marked without a link are not public yet.

## Status

Early design and setup stage. The UI, the data model and the stack are decided; the code is just starting. Expect things to move fast and break.

## Get involved

Read the [contributing guide](https://github.com/dagpath-dev/.github/blob/main/CONTRIBUTING.md) and the [code of conduct](https://github.com/dagpath-dev/.github/blob/main/CODE_OF_CONDUCT.md). Security issues go through the process in [SECURITY.md](https://github.com/dagpath-dev/.github/blob/main/SECURITY.md).
