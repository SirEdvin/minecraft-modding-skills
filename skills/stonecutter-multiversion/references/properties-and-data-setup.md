# Structured properties and data-driven setup

## Keep three inputs distinct [3][4][12][13]

- A setup file registers projects and branches. A properties file supplies values to registered projects. A version catalog selects dependency aliases. Changing a tag cannot register a missing node.
- Keep `org.gradle.*` startup settings in native `gradle.properties`; the plugin cannot retroactively configure its launcher.
- On 0.10.1 `setupDefaultProperties` checks `stonecutter.properties.*` in order: settings directory, branch directory, then tree/controller directory. These can coincide. A separate node file in `versions/<project>/` is not auto-loaded; use `sc.properties.load(file("stonecutter.properties.toml"))` in the relevant node script if that file exists. Native `gradle.properties` is separate.[5]
- Supported extensions include `.toml`, `.yaml`, `.yml`, `.json5`, `.json`. Avoid competing defaults in one directory: the wiki describes first match, TOML before YAML before JSON, not an automatic merge of sibling formats.
- Load additional files with `sc.properties.load(file(...))` on 0.9.8 and 0.10.x. Confirm which project owns that relative path.
- Read effective non-secret values per node before and after migration. A successful configuration does not prove a value stayed the same.

## Accessors by pin [3][4][5]

| Need | 0.9.8 | 0.10.x |
| --- | --- | --- |
| Required string | `get<String>` | `get` or `[]` |
| Optional string | `getOrNull<String>` | `getOrNull` |
| Required typed value | `get<T>` | `getAs<T>` |
| Optional typed value | `getOrNull<T>` | `getAsOrNull<T>` |
| Provider | Check pin | `getLazy` |
| Raw path | Colon-separated | Dots preferred; colons accepted |
| Fallback | Project property including node values | `providers.gradleProperty` |
| Visibility via project properties | Exposed | Controlled by `expose_properties` |

For `[mod]` containing `id = "example"` and `enabled = true` on 0.10.x:

```kotlin
val id = sc.properties["mod.id"]
val enabled = sc.properties.getAs<Boolean>("mod.enabled")
val fromFile = sc.properties.contains("mod.id", true)
```

- `contains(name, true)` checks structured primitives only. `contains(name)` also checks the provider fallback. A map is not a scalar. Use `rawOrNull` for composites.
- A structured null suppresses fallback in `StructuredPropertiesImpl`. Do not assume it means the same thing as an absent key.
- `getAsOrNull` conflates missing and unconvertible. Use strict conversion for required keys; a mistyped Boolean must not silently disable a release feature.
- `getLazy` supplies a `Provider<String>`, not a parsed number or a Groovy closure.
- In Groovy use `props.getAs('mod.enabled', Boolean)` with `def props = stonecutter.properties`. On 0.10.1 `props['mod.id']` and `'mod.id' in props` also work; do not assume these operators on 0.10.
- `versions/<project>/gradle.properties` can remain visible through `project.property` while missing through the provider fallback. Compare both explicitly. A root property is not the only possible Gradle provider input.
- A plugin applied in a node's `plugins {}` block can read its configuration before the script body runs. Fix the point of consumption; adding a late extra property may not help.
- Migrate project-property reads before disabling `expose_properties`. Check companion plugins as well as local scripts.

## Tag resolution [5][12]

- Defaults: `sc.current.project` and the nonempty branch name. Flat loader-suffixed projects usually need separate loader and logical-version tags.
- Use the actual naming convention; a prerelease label can itself contain hyphens. Prefer the registered logical version to reconstructing it from a directory.
- `sc.properties.tags(version, loader)` adds tags. On 0.10 `sc.properties.reset()` clears defaults too. Reapply all required tags deliberately.
- Avoid whitespace and empty `:` segments in tags. Quote dotted TOML keys when they should remain one segment.
- In 0.10.1 `StructuredPropertiesHolder` can remove matching contiguous tag segments while resolving a path. A given tag is used at most once in a candidate match.
- Among matching entries the deeper path wins; later entries break equal-depth ties. Do not rely on the order of the arguments to `tags` to resolve collisions.
- `raw()` and `rawOrNull()` combine matching entries of the selected composite kind, shallow first. Lists concatenate; maps merge with deeper/later conflicts winning. Look for duplicate list elements.
- Convert a Kotlin raw list with `sc.properties.raw("my_list").to<List<String>>()`. In Groovy inspect the structured value rather than copying a reified call.
- Use non-sensitive inputs and redact logs before sharing: duplicate diagnostics include the previous value, not just its key. `warn_duplicate_properties` raises these messages from debug to warning; some tagged overrides are intentional. Check both an expected match and a node where it should be absent.

## Data-driven registration [3][4][13]

Choose one representation for settings and CI. A simple file in `versions.json`:

```json
{
  "$schema": "https://stonecutter.kikugie.dev/settings-schema/0.9.json",
  "vcs": "1.21.1",
  "versions": ["1.20.1", "1.21.1"]
}
```

```kotlin
stonecutter.create(rootProject) { load(file("versions.json")) }
```

- Prefer JSON/JSON5 for cross-line setup. Despite the wiki version boundary, simple `versions` arrays loaded from both `.toml` and `.yaml` files on 0.9.8. This does not establish support for every field or older patch.
- On 0.10.x `load` also accepts serialized text; it defaults to JSON. Supply a converter for other formats. Do not pass a filename as if it were the serialized document.
- Pin the editor schema to the target line where available. `latest.json` is moving; a valid editor schema does not establish plugin support.[14][15]
- Flat: use a `versions` array. Branches first: map branch names to version lists. Versions first: map versions to the branches that contain them. The root branch key is `""`.
- Compact forms: `1.21.1`, `1.21.1-fabric:1.21.1`, `1.21.1::custom-build.gradle.kts`, `1.21.1-fabric:1.21.1:custom-build.gradle.kts`.
- Expanded entries require `project`; `version` and `buildscript` are optional. `vcs` names a project, not a logical version or predicate.

## Inheritance and CI

- 0.9.x: implicit branch inheritance copies root versions declared so far. Declare other combinations explicitly.
- 0.10.x: a branch can use `inherit("common")`; in a data file use `"inherit": "common"`. Use `""` for root, `"*"` for all or a list of branches.
- Inheritance is lazy and non-transitive. If B inherits A and C inherits B, C receives only B's own entries. Local definitions win over inherited entries.
- Expand the effective matrix before calculating CI coverage. Do not count only top-level versions or assume every branch has every node.
- A narrowed CI matrix must resolve a registered VCS project even in detached mode. Settings validate `vcsVersion` before controller activation. `active null` removes only the active selection; otherwise keep the active ID registered too.[5] Verify the complete matrix outside the narrowed job.

## Verification

Invoke `./gradlew projects` through `terminal`. Compare every registered path and its selected non-secret property values to the expected matrix; test both presence and fallback before a full build.

## Sources

- [3] https://stonecutter.kikugie.dev/blog/changes/0.9
- [4] https://stonecutter.kikugie.dev/blog/changes/0.10
- [5] https://codeberg.org/stonecutter/stonecutter/commit/4249ee81211a588e47c16f08381a197e6b75ab23
- [12] https://stonecutter.kikugie.dev/wiki/v2/reference/gradle-api/structured-properties
- [13] https://stonecutter.kikugie.dev/wiki/v2/reference/gradle-api/data-driven-setup
- [14] https://stonecutter.kikugie.dev/settings-schema/0.9.json
- [15] https://stonecutter.kikugie.dev/settings-schema/latest.json
