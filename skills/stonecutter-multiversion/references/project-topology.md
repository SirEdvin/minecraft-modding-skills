# Project topology and task discovery

## Read settings before directories [5][22]

- A tree owns a controller and one active selection, possibly detached. Keep branches in one tree when they must switch together. Use separate trees when changes need independent active states.
- A branch is a source family with its own template, `src/` and `versions/`. The root branch ID is `""`. A node is a buildable project in a branch.
- A Gradle root outside the trees may legitimately build ordinary modules. A controller itself is not a Java node.
- Directory names and project paths differ when settings remap `projectDir`. Do not manufacture a `:projects:` prefix from a directory.
- Inventory actual plugins and descriptors per node. A `forge` branch can host NeoForge nodes; folder names do not prove the runtime loader.
- `tree.nodes` enumerates branch-specific projects; `tree.versions` deduplicates metadata. Use the former to budget per-branch builds and artifacts.
- On 0.10.1 `sc.tree.node(sc.node.hierarchy)` handles root-branch paths. On base 0.10 an exception here may be the fixed lookup bug, not an unregistered project.

## Flat multi-loader projects [26]

Use a common source set when loader differences are localized or mixins dominate. Give each loader its native template while keeping the logical Minecraft version independent of the project ID.

```kotlin
stonecutter.create(rootProject) {
    version("1.21.1-fabric", "1.21.1").buildscript("build.fabric.gradle.kts")
    version("1.21.1-neoforge", "1.21.1").buildscript("build.neoforge.gradle.kts")
    vcsVersion = "1.21.1-fabric"
}
```

```kotlin
stonecutter active "1.21.1-fabric"
stonecutter parameters {
    val (version, loader) = current.project.split('-', limit = 2)
    properties.tags(version, loader)
    constants.match(loader, "fabric", "neoforge")
}
```

- These are settings and controller fragments for 0.10.x. Supply each named build script. Do not copy the simple split when prerelease names contain extra hyphens.
- A raw `1.21.1-fabric` logical version compares below the actual release. Use the full name for the directory, switch and VCS selection, not for Minecraft predicates.
- Define every supported loader constant on every node, including absent loaders as false. Guard optional API targets; do not make a required dependency optional to conceal a property error.
- Prefer separate loader templates to a single script that applies incompatible loader plugins. Keep common defaults in structured properties or convention logic.

## Independent trees and branches [22]

Use branches for larger loader-specific codebases or when publishing a common artifact separately. For two explicitly included modules, an illustrative Kotlin settings layout is:

```kotlin
include(":alpha", ":beta")
for (project in rootProject.children) project.projectDir = file("projects/${project.name}")
stonecutter {
    create("alpha", "beta") {
        versions("1.20.1", "1.21.1")
        branch("fabric")
        branch("forge")
        vcsVersion = "1.20.1"
    }
}
```

- Restrict directory mapping to intended children in a larger repository. Each tree needs its own controller, templates and active state.
- Common `projects/alpha/versions/1.20.1/` maps to `:alpha:1.20.1`; `projects/alpha/fabric/versions/1.20.1/` maps to `:alpha:fabric:1.20.1`.
- A bare `branch("fabric")` takes root versions. On 0.9.x declare them first; on 0.10 inheritance is lazy. Set an explicit subset when only some versions support a loader.
- Use `node.branch.id` in controller parameters and `sc.branch.id` in node scripts. Do not parse a loader suffix if the branch already encodes it.
- A same-version common dependency can use `project(":alpha:${sc.current.project}")` when the IDs match. For direct packaging of common sources and resources also check the common generation dependency for inactive nodes.
- `buildFileName` redirects in settings can select a special script for one node. Track them through renames and removals.

## Choose the task scope

Invoke through `terminal` in a trusted working copy:

```bash
./gradlew projects
./gradlew tasks --all
```

- In the example `./gradlew ":alpha:Set active project to 1.21.1"` scopes the switch. An unqualified task can match every tree with that task, not necessarily every tree in the repository.
- `build` selects matching tasks across projects. `:build` asks for the root task and its dependencies. Check which buildable leaves actually ran.
- Switch and compile separately. Keep the active state of unrelated trees unchanged. Restore deliberate local state after temporary experiments; use the VCS selection for the intended commit.
- For a read-only audit inspect scripts and CI with `read_file` and `search_files`; even Gradle configuration may generate files.

## Full-file overrides

- Inspect each `versions/<project>/src/` before touching shared files. A same-path inactive override can suppress a generated copy without removing a shared active source.
- With that node active both copies may reach compilation. A duplicate class is not fixed by deleting the generated directory.
- Exclude the *shared copy only* for the affected node in the consuming Java, Kotlin, resource and aggregate source views (`allJava`, `allSource`) as applicable. A preprocessing exclusion alone copies the input unchanged.
- Verify both active positions and inspect the packaged class or resource. Prefer smaller deltas when full-file maintenance is brittle.

## Templates and companion tools [6][24][25][26]

- The reviewed Fabric, NeoForge and multi-loader settings pin base 0.10. Templates are examples, not release feeds. Check their wrapper, repository policy and addons separately.
- Fabric and multi-loader use `dev.kikugie.loom-back-compat` across the remapping boundary at 26.1. `loomx.modJar` and `loomx.modSourcesJar` are shim providers, not Stonecutter tasks.
- NeoForge examples make `createMinecraftArtifacts` depend on `stonecutterGenerate` and use `StonecutterTaskMutexService` for contention. Do not serialize unrelated work.
- `buildAndCollect` is template logic. Inspect the selected archive providers. Do not automatically turn `mod.group` metadata into Gradle publication coordinates.
- IntelliJ Stonecutter Dev needs a Gradle sync after model changes. Run Anything `sc rl`, `sc vcs`, `sc sw`, `sc run` are IDE actions, not shell commands. Its commit check can warn or reset; inspect the actual diff.
- Fletching Table is optional and separate. If already applied, trace generated mixins, entrypoints, languages, relocation, mod dependency resolution and class-tweaker conversion to that plugin before changing Stonecutter handlers.

## Sources

- [5] https://codeberg.org/stonecutter/stonecutter/commit/4249ee81211a588e47c16f08381a197e6b75ab23
- [6] https://codeberg.org/stonecutter/docs/commit/9fcc1ea0201e7d9c88c234fbaec04af9ebc98984 — `docs/wiki/v2/reference/ij-plugin/`, `reference/fletching-table/`, `guides/tips/`
- [22] https://stonecutter.kikugie.dev/wiki/v2/reference/gradle-api/project-model
- [24] https://codeberg.org/stonecutter/template-fabric
- [25] https://codeberg.org/stonecutter/template-neoforge
- [26] https://codeberg.org/stonecutter/template-multiloader
