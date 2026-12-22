---
name: stonecutter-multiversion
description: Use Stonecutter //? guards and switch Minecraft nodes.
license: MIT
compatibility: Stonecutter 0.10.x needs Gradle 9.7+ on a Java 25 Gradle build/daemon JVM; 0.9.8 needs Gradle 9.0+ on a Java 21 Gradle build/daemon JVM. The two lines differ in API and defaults, so match every example to the pinned plugin version.
metadata:
  version: "0.4.2"
  author: Hermes
  hermes-tags: "Stonecutter, Gradle, Minecraft, Modding"
---

# Stonecutter Multi-Version Modding

Maintain compatible game and loader variants from shared Minecraft mod sources using the project's Gradle wrapper and JDKs. This workflow does not replace loader API guidance or justify sharing code across unrelated implementations. No helper script or IDE plugin is required.

## When to Use

- “Set up Stonecutter for Fabric and NeoForge.”
- “Add a node, remove a loader or switch just one tree.”
- “Fix a conditional, swap, replacement or property that differs by version.”
- “Upgrade Stonecutter without changing the support matrix.”
- “Check that every node builds and the release selects the right JARs.”

## Prerequisites

- Inspect the plugin pin in `settings.gradle(.kts)`, plugin management, aliases and convention builds. Keep the pin unless setup or upgrade is requested.
- Use the repository wrapper (`./gradlew` or `gradlew.bat` on Windows). Install a compatible JDK, select it for Gradle with `JAVA_HOME` if needed and check the daemon JVM separately. Keep the toolchains required by each game version.
- No Stonecutter credentials or special environment variables are required for local work. Private dependencies and publication may have their own requirements.
- Before runtime validation, resolve each task's actual run directory and the operator's authorization for that scenario. Follow the [runtime authorization preflight](references/release-and-migration-contracts.md#preflight-runtime-authorization); an existing EULA file in another project is not permission to copy acceptance.
- For a new mod, inspect the official [Fabric](https://codeberg.org/stonecutter/template-fabric), [NeoForge](https://codeberg.org/stonecutter/template-neoforge) or [multi-loader](https://codeberg.org/stonecutter/template-multiloader) template. Check its actual plugin pin rather than treating it as the latest release.

Release check, 2026-12-14: 0.10.1 was stable and 0.11-alpha.1 was a preview. Before an upgrade check the [Plugin Portal](https://plugins.gradle.org/plugin/dev.kikugie.stonecutter), [0.10 changelog](https://stonecutter.kikugie.dev/blog/changes/0.10) and the separate feeds in the release reference. Match the [wiki](https://stonecutter.kikugie.dev/wiki/v2/) to the installed version.

| Decision | 0.9.8 | 0.10 / 0.10.1 |
| --- | --- | --- |
| Gradle and Gradle JVM minimums | 9.0, Java 21 | 9.7.0, Java 25; embedded Kotlin 2.4 |
| Controller plugin | Apply explicitly | Automatic by default |
| Node Java plugin | Applied automatically | Apply Java or a suitable loader plugin |
| Controller selection / node identity | `current` / `current` | `active` / `current` |
| Predicate versions | `dependencies` | `targets` |
| Typed structured values | `get<T>` | `getAs<T>`; `get` returns a string |
| Processing filters | `filters`, source-set relative | `files`, source-directory relative |
| Controller aggregation | `tasks.named` providers | `tasks.names` qualified paths |

0.10.1 adds Groovy operators and fixes root-node lookup, line-scope over-capture, end-of-file replacements and parallel configuration on Gradle 10. Versioned catalogs and cross-boundary string composition belong to the separate 0.11 preview, not that patch.

## How to Run

For a read-only audit inspect tracked files only. In a trusted working copy invoke these commands from the root; even configuration can write caches or generated files.

```bash
git status --short
./gradlew --version
./gradlew projects
./gradlew tasks --all
```

A tree owns a controller and switches its branches together. Each branch has a source family; each node is a buildable project. The project ID selects the directory and switch target; the logical version drives comparisons. The active selection determines shared source state; the VCS selection is the reset target.

Read the linked package files directly, or in Hermes load one topic on demand with `skill_view(name="stonecutter-multiversion", file_path="references/<file>")`:

- [Project topology](references/project-topology.md) — flat versus branched layouts, overrides, templates and IDE sync.
- [Source and layout](references/source-and-layout.md) — predicates, scopes, swaps, handlers and conditional files.
- [Controller and replacements](references/controller-and-replacements.md) — flags, task ordering, mutexes and reversible rules.
- [Properties and data setup](references/properties-and-data-setup.md) — lookup precedence, typed values, tags, inheritance and CI matrices.
- [Node removal](references/node-removal.md) — move active/VCS selections first or recover a stranded tree.
- [Upgrade to 0.10](references/upgrade-to-0.10.md) — migrate 0.9.8 builds and check 0.10.1 regressions.
- [0.11 preview](references/preview-0.11.md) — evaluate alpha catalogs, remaps and changed replacement composition in isolation.
- [Release and migration contracts](references/release-and-migration-contracts.md) — compare effective inputs, runtime checks, production artifacts and publication evidence.

## Quick Reference

```text
./gradlew projects
./gradlew tasks --all
./gradlew "Set active project to 1.20.1"
./gradlew "Refresh active project"
./gradlew "Reset active project"
./gradlew :1.20.1:build
./gradlew build
```

## Procedure

1. Map each controller, branch, project ID, logical version, active/VCS selection, loader, script, properties, toolchain and task path. Use the actual discovered names in place of example IDs. Check for local edits before switching; isolate work rather than overwriting them.

2. For a minimal new 0.10.1 Kotlin DSL project with a compatible wrapper, create these three files. In an existing mod adapt only missing pieces. This example tests source processing, not a loader runtime.

   `settings.gradle.kts`:

   ```kotlin
   plugins { id("dev.kikugie.stonecutter") version "0.10.1" }
   rootProject.name = "probe"
   stonecutter.create(rootProject) {
       versions("1.20.1", "1.21.1")
       vcsVersion = "1.21.1"
   }
   ```

   `stonecutter.gradle.kts`:

   ```kotlin
   stonecutter active "1.21.1"
   stonecutter parameters {
       targets["api"] = current.version
   }
   ```

   `build.gradle.kts`:

   ```kotlin
   plugins { java }
   ```

   Use `version("1.21.1-fabric", "1.21.1")` when project ID and comparison version differ. For Groovy set `kotlinController = false` and `centralScript = "build.gradle"` in settings; the central script is the node template, not the controller.

3. Set controller flags before assigning `active` once. A literal is rewritten. For `stonecutter active file("active.txt")` seed that file with one registered ID. Detached `stonecutter active null` uses generated sources for all nodes. Keep ordinary Gradle dependencies and tasks in node scripts, not `parameters`. Require one textual match across the entire controller, including comments: the first match wins. If ambiguous, remove stale examples or use file-backed selection.

4. Prefer a small conditional over a whole-file override. For the example create `src/main/java/Example.java` in the active state:

   ```java
   class Example {
       //? if api: >=1.21
       int modern = 1;
       // keep this comment
       //? if <1.21
       //int legacy = 2;
       // keep this one too
   }
   ```

5. Switch, verify the effective active ID and generated sources, then compile in a separate invocation. Use qualified controller paths to avoid switching unrelated trees. Inspect shared and generated text; in the example the legacy declaration becomes live and both ordinary comments stay comments.

   ```bash
   ./gradlew "Set active project to 1.20.1"
   ./gradlew build
   ```

6. When adding a node, update registration, dependencies, metadata, runtime tests, CI and publication selectors together. When removing one, move both selections before deletion. Run the actual node tasks for the affected client, dedicated server, datagen and tests; do not infer them from the example.

7. For a commit, reset each affected attached tree to its VCS selection in a separate invocation. Review the diff, repeat after initial formatting normalization and check all nodes again. For a temporary experiment restore the prior intended state instead. Verify the effective active ID after every reset or restoration, before building.

   ```bash
   ./gradlew "Reset active project"
   git diff
   ```

## Pitfalls

- Switch and build in separate Gradle runs: source links are configured before the switch executes. Reset is not an undo command. Refresh can repair stale directive state but does not restore lost edits.
- Do not edit `versions/<project>/build/generated/stonecutter/`. Same-path overrides under a node's `src/` can mask inactive output yet collide with shared active sources. Test both positions.
- Do not apply `java` or `base` to a tree controller. A non-controller repository root may legitimately own tasks. `build` selects matching tasks across projects; `:build` only targets the root and its dependencies.
- `buildAndCollect` comes from templates. Do not invoke internal generation tasks manually, assume every node publishes, or treat a dry run as an upload.
- Validate actual transformed resources. A successful build may include stale active inputs, silently skipped tasks or no tests.

## Verification

Invoke this single check and compare the reported build and compile tasks with the expected node paths. It verifies only executed build work, not gameplay, test discovery or publication.

```bash
./gradlew build
```
