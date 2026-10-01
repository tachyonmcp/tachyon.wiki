# 🧩 Extension API shape

Java registration is shared; Kotlin adaptation differs by feature. Review gaps live in [[findings]].

| Surface | Current shape | Proof |
|---|---|---|
| Configurable extensions | Class selects typed builder; generic Kotlin receiver forwards to Java | [TachyonServerBuilder#withExtension](https://github.com/tachyonmcp/tachyon/blob/cf8f85f7/tachyon-kotlin/src/main/kotlin/dev/tachyonmcp/kotlin/server/config/TachyonServerBuilder.kt) |
| Skills | Imported builder extension; property scope with Kotlin duration, registry composition, cache hints, negotiation | [skills](https://github.com/tachyonmcp/tachyon/blob/cf8f85f7/tachyon-kotlin/src/main/kotlin/dev/tachyonmcp/kotlin/server/config/SkillsExtensions.kt), [SkillsScope#applyTo](https://github.com/tachyonmcp/tachyon/blob/cf8f85f7/tachyon-kotlin/src/main/kotlin/dev/tachyonmcp/kotlin/server/config/SkillsExtensions.kt) |
| Tasks | Required connector plus Kotlin property scope; Kotlin durations converted at boundary | [tasks](https://github.com/tachyonmcp/tachyon/blob/cf8f85f7/tachyon-kotlin/src/main/kotlin/dev/tachyonmcp/kotlin/server/config/TasksExtensions.kt), [TasksScope#applyTo](https://github.com/tachyonmcp/tachyon/blob/cf8f85f7/tachyon-kotlin/src/main/kotlin/dev/tachyonmcp/kotlin/server/config/TasksExtensions.kt) |
| Connector | Required get/cancel/update; optional legacy list/awaitResult; missing required hooks rejected on build | [TaskConnector.Builder#build](https://github.com/tachyonmcp/tachyon/blob/cf8f85f7/tachyon-api/src/main/java/dev/tachyonmcp/api/server/features/tasks/TaskConnector.java) |
| Task snapshots | Receiver builder; Kotlin time types; copy starts from previous snapshot and advances revision; Java validates result; explicit synthetic JVM facade `TaskSnapshots` | [TaskSnapshotBuilder#build](https://github.com/tachyonmcp/tachyon/blob/cf8f85f7/tachyon-kotlin/src/main/kotlin/dev/tachyonmcp/kotlin/server/domain/TaskSnapshotFactories.kt) |
| Custom methods | Bootstrap registers synchronous throwing SAM | [ExtensionContext#registerHandler](https://github.com/tachyonmcp/tachyon/blob/cf8f85f7/tachyon-api/src/main/java/dev/tachyonmcp/api/server/extensions/ExtensionContext.java), [ExtensionMethodHandler#handle](https://github.com/tachyonmcp/tachyon/blob/cf8f85f7/tachyon-api/src/main/java/dev/tachyonmcp/api/server/extensions/ExtensionMethodHandler.java) |

Canonical behavior: [[extensions]], [[tasks]], [[tachyon-extensions-skills]], [[tachyon-kotlin]].

Repeated `tasks`/`skills` calls replace scoped settings, including defaults; generic `withExtension` configurers mutate the retained Java builder. [TasksScope#applyTo](https://github.com/tachyonmcp/tachyon/blob/cf8f85f7/tachyon-kotlin/src/main/kotlin/dev/tachyonmcp/kotlin/server/config/TasksExtensions.kt), [SkillsScope#applyTo](https://github.com/tachyonmcp/tachyon/blob/cf8f85f7/tachyon-kotlin/src/main/kotlin/dev/tachyonmcp/kotlin/server/config/SkillsExtensions.kt), [TachyonServerBuilder#withExtension](https://github.com/tachyonmcp/tachyon/blob/cf8f85f7/tachyon-kotlin/src/main/kotlin/dev/tachyonmcp/kotlin/server/config/TachyonServerBuilder.kt).


---

<sub>📄 source [`.llm-wiki/concepts/extension-api-shape.md`](https://github.com/tachyonmcp/tachyon/blob/HEAD/.llm-wiki/concepts/extension-api-shape.md) · updated 2026-10-01 · verified at [`cf8f85f7`](https://github.com/tachyonmcp/tachyon/commit/cf8f85f7) · tags [concept, extensions, kotlin]</sub>
