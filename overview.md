# 🛰️ Overview

Tachyon = MCP **server** library. Netty Streamable-HTTP transport, JSON-RPC, virtual-thread handlers. Java 21 first, Kotlin DSL on top. Speaks two MCP revisions at once: **2025-11-25** (session, `initialize`) and **2026-07-28** (stateless, per-request `_meta`). See [[protocol-versions]].

## 📦 Modules

Root `pom.xml:12` version `1.0.0-SNAPSHOT`. Java `21` (`pom.xml:64`), Kotlin `2.2.21` (`pom.xml:65`), Jackson **3** `3.2.2` (`pom.xml:74`, package `tools.jackson.*`), Netty `4.2.18.Final` (`pom.xml:85`).

```mermaid
graph TD
  api[tachyon-api] --> core[tachyon-core]
  core --> kotlin[tachyon-kotlin]
  kotlin --> ktschema[tachyon-kotlin-kt-schema]
  core --> ext[tachyon-extensions]
  core --> testkit[tachyon-testkit]
  core --> integ[integrations/*]
  core --> e2e[e2e]
  core --> conf[conformance]
  bom[tachyon-bom]
```

| Module | Role | Page |
|---|---|---|
| `tachyon-api` | Public SAMs, descriptors, results, JSON SPI. No Netty. | [[tachyon-api]] |
| `tachyon-core` | Everything runtime | [[tachyon-core]] |
| `tachyon-kotlin` | DSL + coroutines | [[tachyon-kotlin]] |
| `tachyon-kotlin-kt-schema` | Reflection JSON-schema factory for Kotlin classes | [[tachyon-kotlin]] |
| `tachyon-extensions` | Skills extension, sample tools | [[tachyon-extensions]] |
| `tachyon-testkit` | HTTP test clients/asserts | [[tachyon-testkit]] |
| `integrations/*` | 5 modules ([`integrations/pom.xml:23-27`](https://github.com/tachyonmcp/tachyon/blob/582f9c52/integrations/pom.xml#L23-L27)) | [[integrations]] |
| `tachyon-bom` | `dependencyManagement` only | — |
| `e2e`, `conformance`, `reports` | profile-only modules (`pom.xml` `<profiles>`) | [[testing]] |

## 🎯 The one type users hold

`TachyonServer` interface [`tachyon-core/src/main/java/dev/tachyonmcp/core/server/TachyonServer.java:23`](https://github.com/tachyonmcp/tachyon/blob/582f9c52/tachyon-core/src/main/java/dev/tachyonmcp/core/server/TachyonServer.java#L23) — `AutoCloseable`, exposes registries `tools()/resources()/prompts()/tasks()/completions()`, `notifications()`, `start()`, `port()`, `close()`. Factory `TachyonServer.builder()` → `DefaultServerBuilder` (`:87`).

Two-phase: `build()` constructs server + runs registrations, **no socket**; `start()` binds Netty.

## 🏗️ Build → start flow

1. `DefaultServerBuilder.build()` [`tachyon-core/src/main/java/dev/tachyonmcp/core/server/DefaultServerBuilder.java:301-340`](https://github.com/tachyonmcp/tachyon/blob/582f9c52/tachyon-core/src/main/java/dev/tachyonmcp/core/server/DefaultServerBuilder.java#L301-L340):
   - default in-memory `SessionEventStore` + `SessionStore`
   - tasks enabled ⇒ auto-add `TasksExtension` if absent
   - executor = `threadFactory` given ? thread-per-task : VT executor `tachyon-vt-*` (`DefaultTachyonServer.java:359-362`)
   - `new DefaultTachyonServer(...)` → run `withTools/withResources/...` callbacks → annotation providers → `validateConfiguration()`; any throw ⇒ `close()` + rethrow.
2. `DefaultTachyonServer` ctor `DefaultTachyonServer.java:300-353`: registries, `registerDefaults()` (`:540-554`), `bootstrapExtensions()` (`:616-632`), change listeners (`:436-460`), session janitor if sessions on.
3. `start()` `DefaultTachyonServer.java:385-421`: lifecycle `ReentrantLock`, `new NettyServer(this, NettyServerConfig…)`, record bound host/port.
4. `close()` `DefaultTachyonServer.java:990-1041` → see [[concurrency]].

## 🧩 Internal seams

| Seam | Where | Page |
|---|---|---|
| `ServerEngine` (internal SPI, extends `TachyonServer`) | [`tachyon-core/src/main/java/dev/tachyonmcp/core/server/internal/ServerEngine.java:39`](https://github.com/tachyonmcp/tachyon/blob/582f9c52/tachyon-core/src/main/java/dev/tachyonmcp/core/server/internal/ServerEngine.java#L39) | [[tachyon-core]] |
| `RpcMethodHandler<I,O>` decode→handle | [`tachyon-core/src/main/java/dev/tachyonmcp/core/server/RpcMethodHandler.java:27`](https://github.com/tachyonmcp/tachyon/blob/582f9c52/tachyon-core/src/main/java/dev/tachyonmcp/core/server/RpcMethodHandler.java#L27) | [[request-lifecycle]] |
| `Protocol` SPI (ServiceLoader) | [`tachyon-core/src/main/java/dev/tachyonmcp/core/protocol/Protocol.java:22`](https://github.com/tachyonmcp/tachyon/blob/582f9c52/tachyon-core/src/main/java/dev/tachyonmcp/core/protocol/Protocol.java#L22) | [[protocol-versions]] |
| `ProtocolRequestMapper` / `ProtocolResponseMapper` | `tachyon-core/src/main/java/dev/tachyonmcp/core/protocol/` | [[protocol-versions]] |
| `ServerExtension` | [`tachyon-api/src/main/java/dev/tachyonmcp/api/server/extensions/ServerExtension.java:11`](https://github.com/tachyonmcp/tachyon/blob/582f9c52/tachyon-api/src/main/java/dev/tachyonmcp/api/server/extensions/ServerExtension.java#L11) | [[extensions]] |
| `ObservationListener` | [`tachyon-core/src/main/java/dev/tachyonmcp/core/server/observability/ObservationListener.java:22`](https://github.com/tachyonmcp/tachyon/blob/582f9c52/tachyon-core/src/main/java/dev/tachyonmcp/core/server/observability/ObservationListener.java#L22) | [[observability]] |
| `SessionStore` / `SessionEventStore` | `tachyon-core/src/main/java/dev/tachyonmcp/core/server/session/` | [[sessions]] |
| `TaskConnector` | [`tachyon-api/src/main/java/dev/tachyonmcp/api/server/features/tasks/TaskConnector.java:22`](https://github.com/tachyonmcp/tachyon/blob/582f9c52/tachyon-api/src/main/java/dev/tachyonmcp/api/server/features/tasks/TaskConnector.java#L22) | [[tasks]] |

## 🔧 Build commands

`Makefile` targets: `build` (mvn verify), `test`, `lint`, `format`, `ci` = clean lint build revapi, `conformance`, `examples`, `mcp-inspector`. CI runs `make ci` ([`.github/workflows/build.yml`](https://github.com/tachyonmcp/tachyon/blob/582f9c52/.github/workflows/build.yml)). Details [[testing]].


---

<sub>📄 source [`.llm-wiki/overview.md`](https://github.com/tachyonmcp/tachyon/blob/HEAD/.llm-wiki/overview.md) · updated 2026-09-14 · verified at [`582f9c52`](https://github.com/tachyonmcp/tachyon/commit/582f9c52) · tags [concept, architecture]</sub>
