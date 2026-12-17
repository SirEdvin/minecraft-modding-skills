# Controller, task orchestration and replacements

## Configuration boundaries [4][16]

- Settings declare trees. A controller configures one tree. Nodes each execute a build template. `parameters {}` supplies lazy preprocessing inputs, not arbitrary cross-project configuration.
- 0.9.8 requires `plugins { id("dev.kikugie.stonecutter") }` in the controller. 0.10.x normally applies it automatically. Check `auto_apply_plugin` before removing a block.
- Assign `stonecutter active` exactly once. Put controller flags before that statement. A literal is rewritten; a file-backed value needs an existing UTF-8 project name; detached `null` links no shared active source. The [controller rewriter](https://codeberg.org/stonecutter/stonecutter/raw/commit/4249ee81211a588e47c16f08381a197e6b75ab23/stonecutter/src/main/kotlin/dev/kikugie/stonecutter/controller/StonecutterControllerManager.kt) replaces the first textual match, even in a comment. A commented `stonecutter active "1.19.4"` ahead of a live selection can absorb the switch. Require one textual match or use file-backed selection. Check the actual active ID and live source after each switch/reset before a separate build.
- Read controller state with `stonecutter.current` on 0.9.8 or `stonecutter.active` on 0.10.x. A node's `sc.current` always describes that node, not necessarily the active one.
- `parameters` uses `dependencies` for predicate versions on 0.9.8 and `targets` on 0.10.x. Inside the block prefer `project.property` to traversing `node.project` on 0.9.7+. Verify structured-property timing separately.

## Aggregate tasks without premature configuration

Only use a leaf task registered by the relevant plugin. Example **if** every selected node provides `publishMods`, in the 0.10.x controller:

```kotlin
tasks.register("publishModsAndAnnounce") {
    group = "publishing"
    dependsOn(stonecutter.tasks.names("publishMods"))
}
```

- This registers a dependency, not an announcement implementation or permission to publish.
- 0.9.8: `dependsOn(stonecutter.tasks.named("publishMods"))` returns lazy providers. Do not force them with `.get()`.
- 0.10.x: prefer `names` for qualified paths. The old `named` is deprecated and incompatible with Isolated Projects. This does not deprecate Gradle's `tasks.named`.
- Filter at selection time: `stonecutter.tasks.names("publishMods") { metadata.project.endsWith("-snapshot") }`. Validate the resulting path set against the expected leaf matrix.
- In Groovy on 0.10.1 use `stonecutter.tasks.names('publishMods')` without a filter. The JVM overload supplies the default; do not pass the wiki's explicit `null` to a non-null filter.[5]
- Inspect `./gradlew tasks --all`. A registered umbrella task does not establish that its leaves are all selected.

## Order, dependencies and concurrency [3][16]

- `dependsOn` requests work. `stonecutter.tasks.order` sequences selected tasks; it does not pull in their producers or order unrelated prerequisites.
- Order the task that actually contends, not an aggregate delegating to it. Register ordering once to avoid cycles. Since 0.9.3 missing tasks can be skipped, so validate coverage separately.
- Default ordering compares logical versions. Use a comparator for ties such as `versionComparator.thenComparingInt { if (it.metadata.project.endsWith("fabric")) 1 else 0 }` where the naming convention supports it.
- If order is irrelevant, bound concurrency instead. The service is available on 0.9.8 and 0.10.x. Example for a real `runDatagen` task in a node script:

```kotlin
import dev.kikugie.stonecutter.controller.task.StonecutterTaskMutexService

val lock = StonecutterTaskMutexService.create(gradle, "runDatagen")
tasks.named("runDatagen") { usesService(lock) }
```

- Reuse the service name across competing tasks. A mutex is not a dependency, a deterministic ordering or a distributed lock.
- For parallel NeoForge artifact generation, isolate contention to `createMinecraftArtifacts` rather than serializing all builds.
- When a loader task consumes generated main sources early, the wiki pattern is `tasks.named("createMinecraftArtifacts") { dependsOn("stonecutterGenerate") }`. Verify both tasks and the actual consumer first. `stonecutterPrepare` was folded into generation on 0.10.
- Iterate `for ((project, switch) in stonecutter.tasks.switch) switch.configure { }` to extend switch tasks. Use public switch names rather than IDE or `stonecutter-impl` tasks for daily work.

## Flag diagnosis [5][16]

Prefix Gradle property suffixes with `dev.kikugie.stonecutter.`. Defaults below follow `StonecutterFlag` at 0.10.1. Settings apply above controllers; local flags do not propagate. Check the owning script and its `gradle.properties`.

| Suffix | Default | Scope and effect |
| --- | --- | --- |
| `hard_mode` | false | Settings; Groovy conventions and compatibility notice |
| `auto_apply_plugin` | true | Controller; automatic plugin application |
| `generate_sources_on_sync` | true | Controller; preprocessing during IDE sync |
| `generate_switch_actions` | true | Controller; switch run configurations |
| `serialize_tree_model` | true | Controller; model cache for IDE/addons |
| `extra_source_check` | true | Controller; discover late-added roots |
| `implicit_receiver` | `minecraft` | Controller; implicit comparison target |
| `generate_manifest` | true | Controller; Stonecutter JAR attributes |
| `line_separator` | empty | Controller; preserve line endings unless set |
| `suppressed_warnings` | empty | Controller; suppress matching warning IDs, never errors |
| `short_extension` | true | Local; Gradle property only, read before script configuration |
| `expose_properties` | true | Local; export structured values to project extras |
| `warn_duplicate_properties` | false | Local; warn on overwrites; previous values appear in logs |

- On 0.9.x the presence of `dev.kikugie.stonecutter.no_short_extension`, even set to `false`, disables `sc`. Prefer the full extension if unavailable.
- On 0.10.1 Groovy flag indexing accepts keys or flag constants. A local change cannot set a flag owned by another scope.
- Generation failures during sync often indicate malformed directives. Do not disable sync, late discovery or modeling as a general fix. Inspect diagnostics first; narrow warning suppression to a known ID.
- If manifests are enabled, check `Stonecutter-Plugin-Version`, `Stonecutter-Gradle-Version`, `Stonecutter-Node-Project`, `Stonecutter-Node-Version`. These identify outputs, not runtime compatibility.

## Global replacement policy [4][17]

```kotlin
stonecutter {
    replacements.string(current.parsed >= "1.21", "me_imports") {
        replace("io.github.me", "dev.me")
    }
}
```

- Direction first, identifier second. True selects forward; false selects reverse. Do not mistake direction for enablement. The identifier-first overload is deprecated.
- No ID means enabled by default. `me_imports` starts disabled, `!me_imports` starts enabled. Use `//~ me_imports` to enable or `//~ !me_imports` to disable subsequent processing.
- This sets state, not a toggle. Put file-wide activation before code. Multiple IDs can share a directive; 0.10 also accepts commas.
- On 0.10.x narrow by source-relative `include("com/example/client/**")` and `exclude("com/example/client/legacy/**")`. An explicit ID directive can activate a replacement outside its normal filter. Do not use a filter as an absolute prohibition.
- A global rule can also touch comment-less resources. Review package names, metadata and literal data, not just imports.

## Locality, overlap and reversibility

- Use `//~ if >=1.21 '.getName()' -> '.name' {` through `//~}` for a scoped local rule. Nested rules accumulate. Quote non-identifiers with single quotes; escape embedded quotes with `\'`.
- 0.10.x supports multiple same-direction pairs per declaration. `as name` activates from the declaration and permits later disabling. `as _` applies to the remainder without a disable handle.
- Shared identifiers couple local and global state. Use distinct IDs unless this is deliberate.
- 0.9.x rejects ambiguous and cyclic string graphs up front. 0.10.x checks actual matches, errors on ambiguous mappings, and leaves cyclic matches intact. Whole-key chains can span local and global rules.
- For ordinary overlapping matches prefer an earlier start, then a longer match at equal start. Avoid identical ranges that rely on regex registration order. A directive breaks the region being matched.
- Check already-transformed output stays stable on refresh. Test a valid later match after a rejected overlap and a final token without a newline on 0.10.1. Re-evaluate cross-boundary matches on the 0.11 preview.
- Prefer strings. Regex needs explicit direct and reverse patterns and replacements. On 0.10 `replacements.perl` adds PCRE syntax and case conversion after string and regex processing. Independently test both directions; do not assume an inverse exists.

## Verification

Run switch and reset as separate invocations. Compare shared and inactive results, repeat after normalization and inspect `git diff`. Build every node; one successful direction does not prove a reversible rule.

## Sources

- [3] https://stonecutter.kikugie.dev/blog/changes/0.9
- [4] https://stonecutter.kikugie.dev/blog/changes/0.10
- [5] https://codeberg.org/stonecutter/stonecutter/commit/4249ee81211a588e47c16f08381a197e6b75ab23
- [16] https://stonecutter.kikugie.dev/wiki/v2/reference/gradle-api/project-controller
- [17] https://stonecutter.kikugie.dev/wiki/v2/reference/syntax/replacements
