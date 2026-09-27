# 🎓 tachyon-extensions-skills

Verdict: standalone module (split out of `tachyon-extensions`) exposing `SKILL.md` directories as `skill://` resources + `skills/list|get` + `resources/directory/read`. `tachyon-extensions` keeps a transitive dependency on this module so `dev.tachyonmcp.extensions.skills.*` stays on the classpath of existing `tachyon-extensions` consumers.

## 🎓 SkillsExtension

[`extensions/tachyon-extensions-skills/src/main/java/dev/tachyonmcp/extensions/skills/SkillsExtension.java`](https://github.com/tachyonmcp/tachyon/blob/89be3224/extensions/tachyon-extensions-skills/src/main/java/dev/tachyonmcp/extensions/skills/SkillsExtension.java)

| Aspect | Value | Proof |
|---|---|---|
| registration | `ConfigurableExtension` + `@ProvidedBy(SkillsExtensionProvider)` ⇒ `withExtension(SkillsExtension.class, b -> b.registry(...))`; builder ctor package-private. 🗑️ deprecated `builder()` → `InstanceBuilder` whose `build()` wraps in private `Standalone` (plain `ServerExtension`, delegates) so `withExtensions(...)` still accepts it | [SkillsExtensionProvider](https://github.com/tachyonmcp/tachyon/blob/89be3224/extensions/tachyon-extensions-skills/src/main/java/dev/tachyonmcp/extensions/skills/SkillsExtensionProvider.java), [SkillsExtension#builder](https://github.com/tachyonmcp/tachyon/blob/89be3224/extensions/tachyon-extensions-skills/src/main/java/dev/tachyonmcp/extensions/skills/SkillsExtension.java), [SkillsExtension.InstanceBuilder](https://github.com/tachyonmcp/tachyon/blob/89be3224/extensions/tachyon-extensions-skills/src/main/java/dev/tachyonmcp/extensions/skills/SkillsExtension.java) |
| id | `io.modelcontextprotocol/skills` | [SkillsExtension#ID](https://github.com/tachyonmcp/tachyon/blob/89be3224/extensions/tachyon-extensions-skills/src/main/java/dev/tachyonmcp/extensions/skills/SkillsExtension.java) |
| advertise | `ALWAYS`, settings `{directoryRead: true}` | [SkillsExtension#advertiseMode](https://github.com/tachyonmcp/tachyon/blob/89be3224/extensions/tachyon-extensions-skills/src/main/java/dev/tachyonmcp/extensions/skills/SkillsExtension.java), [SkillsExtension#serverSettings](https://github.com/tachyonmcp/tachyon/blob/89be3224/extensions/tachyon-extensions-skills/src/main/java/dev/tachyonmcp/extensions/skills/SkillsExtension.java) |
| negotiation | builder `negotiation(...)`, **default `OPTIONAL`** ⇒ serves undeclared clients (e.g. MCP Inspector, stateless 2025-11-25; same advertisement). `REQUIRED` opt-in ⇒ undeclared ⇒ missing required client capability: -32003 (2025-11-25), -32021 + HTTP 400 (2026-07-28); base `resources/list\|read` still served | [SkillsExtension#negotiation](https://github.com/tachyonmcp/tachyon/blob/89be3224/extensions/tachyon-extensions-skills/src/main/java/dev/tachyonmcp/extensions/skills/SkillsExtension.java), [SkillsExtension.Builder#negotiation](https://github.com/tachyonmcp/tachyon/blob/89be3224/extensions/tachyon-extensions-skills/src/main/java/dev/tachyonmcp/extensions/skills/SkillsExtension.java); codes in `McpResponseMapper` (v2025_11_25, v2026_07_28) |
| bootstrap | every skill file → resource (`SKILL.md` named by frontmatter `name` + `description`); text vs blob by `MimeTypes.isText` | [SkillsExtension#bootstrap](https://github.com/tachyonmcp/tachyon/blob/89be3224/extensions/tachyon-extensions-skills/src/main/java/dev/tachyonmcp/extensions/skills/SkillsExtension.java), [SkillsExtension#contents](https://github.com/tachyonmcp/tachyon/blob/89be3224/extensions/tachyon-extensions-skills/src/main/java/dev/tachyonmcp/extensions/skills/SkillsExtension.java) |
| methods | `skills/list` (no pagination; `ttlMs`, `cacheScope`), `skills/get {uri}`, `resources/directory/read {uri}` (children with `inode/directory`) | [SkillsExtension#listSkills](https://github.com/tachyonmcp/tachyon/blob/89be3224/extensions/tachyon-extensions-skills/src/main/java/dev/tachyonmcp/extensions/skills/SkillsExtension.java), [SkillsExtension#getSkill](https://github.com/tachyonmcp/tachyon/blob/89be3224/extensions/tachyon-extensions-skills/src/main/java/dev/tachyonmcp/extensions/skills/SkillsExtension.java), [SkillsExtension#readDirectory](https://github.com/tachyonmcp/tachyon/blob/89be3224/extensions/tachyon-extensions-skills/src/main/java/dev/tachyonmcp/extensions/skills/SkillsExtension.java) |
| builder | `registry(...)`, `cacheTtlMs ≥ 0`, `cacheScope public\|private` | [SkillsExtension.Builder](https://github.com/tachyonmcp/tachyon/blob/89be3224/extensions/tachyon-extensions-skills/src/main/java/dev/tachyonmcp/extensions/skills/SkillsExtension.java) |

Skill model `SkillsRegistry.Skill(skillPath, frontmatter, files)`, `SkillFile(relativePath, uri, mimeType, sha256 digest, size)`; `skillUri = skill://<path>/SKILL.md` `Skill`.

Wire entry (`skills/list` items, `skills/get` `skill`): generated `Skill(uri, frontmatter, resources)` + `SkillResource(uri, digest, size)` from `protocol/skills-2026-07-28.ts` (ts2java extension mode, package `dev.tachyonmcp.extensions.skills.protocol.v2026_07_28`). Returned as records inside the result maps; core's generic writer encodes them with the extension codecs `SkillsExtension#skillEntry`, `GeneratedCodecs#encode`. Result envelopes (`skills`, `resultType`, `ttlMs`, `cacheScope`; directory `resources`) stay maps: not in the schema. Config maps `Skill.resources` → `List<SkillResource>`, so `"dynamic"` is not representable.

## 📂 Registries

| Impl | Source | Proof |
|---|---|---|
| `FilesystemSkillsRegistry(root)` / `(dir, skillPath)` | dir of skill dirs / single | `FilesystemSkillsRegistry#FilesystemSkillsRegistry` |
| `ClasspathSkillsRegistry(resource[, skillPath])` | `file:` or `jar:` URLs | `ClasspathSkillsRegistry` |
| `CompositeSkillsRegistry` | dup skill path ⇒ IAE | `CompositeSkillsRegistry#CompositeSkillsRegistry` |
| `BaseSkillsRegistry` | dir scan lenient (skip invalid, warn), single strict | `BaseSkillsRegistry` |

Validation `SkillsScanner.buildSkill`: `SKILL.md` required, YAML frontmatter (SnakeYAML `SafeConstructor`) with non-blank `name`+`description`, last path segment == `name` `SkillsScanner#buildSkill`, `FrontmatterParser#parse`. Ignore globs from classpath `META-INF/dev/tachyonmcp/extensions/skills/.mcpignore` (gitignore-ish: anchored `/`, dir `/` suffix) `IgnoreRules`.

## 🧪 Tests

`SkillsExtensionTest`, `SkillsExtensionE2eTest`, registry/parser/ignore tests; fixtures `extensions/tachyon-extensions-skills/src/test/data/skills/`, `src/test/resources/skills/`. Example app [`examples/mcp-skills`](https://github.com/tachyonmcp/tachyon/blob/89be3224/examples/mcp-skills).

## 🪶 Backward compat

Split out of `tachyon-extensions` (`[[tachyon-extensions]]`); revapi checks this artifact against `api.oldVersion` (`revapi-maven-plugin` in its `pom.xml`); waivers in [`extensions/tachyon-extensions-skills/revapi.json`](https://github.com/tachyonmcp/tachyon/blob/89be3224/extensions/tachyon-extensions-skills/revapi.json). [`extensions/tachyon-extensions/revapi.json`](https://github.com/tachyonmcp/tachyon/blob/89be3224/extensions/tachyon-extensions/revapi.json) waives the resulting `java.class.removed` diffs for the moved public types.

Related: [[tachyon-extensions]], [[extensions]].


---

<sub>📄 source [`.llm-wiki/modules/tachyon-extensions-skills.md`](https://github.com/tachyonmcp/tachyon/blob/HEAD/.llm-wiki/modules/tachyon-extensions-skills.md) · updated 2026-09-27 · verified at [`89be3224`](https://github.com/tachyonmcp/tachyon/commit/89be3224) · tags [module, extensions, skills]</sub>
