# Upgrading from 0.9.8 through 0.10.1

## Choose the change [1][3][4]

- Check the settings plugin pin, including plugin management, aliases and convention builds. Do not infer the version from the wrapper or a wiki page.
- 0.9.8: Gradle 9.0+, Java 21+ for Gradle. The parameter-ID annotations help IDEs; they do not enable 0.10 APIs.
- 0.10: Gradle 9.7.0+, Java 25+ for Gradle, Kotlin 2.4 for code compiled against the plugin. Gradle supplies Kotlin for ordinary Kotlin DSL scripts.
- 0.10.1: same floor. Prefer this patch over base 0.10 for the regression cases below. There is no need to opt into 0.11 to get these fixes.
- Do not turn a patch update into a loader port, a new support matrix, or a switch to an alpha.
- Stay on the current line if a contributor, CI job, IDE, loader or convention plugin cannot meet the floor or is mid-release. Test the combination, not just the minimum version number.
- A Java 25 Gradle JVM does not require Java 25 bytecode in a Java 17 or 21 mod. Preserve node toolchains, release targets and run configurations.

## Establish a baseline

1. Start from the VCS project in an isolated checkout. Record the initial diff, resolved properties (redact secrets), task paths and production JAR entries per node.
2. Invoke, each line separately:

   ```bash
   ./gradlew --version
   ./gradlew projects
   ./gradlew tasks --all
   ./gradlew build
   ```

3. Inspect both launcher and daemon JVM; check IDE Gradle JVM, daemon criteria and CI setup too. Set `JAVA_HOME` to the intended JDK when needed. A JVM 25 dependency-resolution error occurs before Java compile tasks can select a toolchain.
4. Raise wrapper and Gradle JVM first, while still on 0.9.8. Rebuild; isolate loader/plugin incompatibility here. Prior 0.9.8 and 0.10 builds worked on Gradle 9.9.1 with Java 25, not a guarantee for every plugin.
5. Update the pin and compatible addons. Compare discovery with baseline before touching sources. For 0.10 → 0.10.1 go straight to patch checks once the baseline is recorded.

## Migration diagnostics [4][5]

| Symptom | Action |
| --- | --- |
| `No type arguments expected` on property `get` | Use `getAs<T>` for typed values. `get` and `[]` now return strings. |
| Missing version-specific Gradle property | Fallback uses `providers.gradleProperty`, not node extras. Use structured data or read the native node property explicitly. |
| Plugin cannot see a structured key during application | Check timing and `expose_properties`; declare the value where the consuming plugin reads it. |
| `compileJava` or source sets absent | Apply `java` or the appropriate loader plugin in the node, not the controller. |
| Resources now change during switching | Inventory global replacements, `.properties`/TOML directives, XML and comment-less handlers. Narrow matches; remove redundant handler registration. |
| Pattern misses files | Move `filters` to `files`; use source-directory relative paths, dropping `java/` or `resources/` where appropriate. |
| Custom source roots unexpectedly processed | Check node-local roots outside `src/` and the configured build directory. Audit generated inputs separately. |
| Invalid bytes or syntax in disabled code | Processed text must be UTF-8. Disabled scopes are still processed. Fix or intentionally exclude the input. |
| Missing `stonecutterPrepare` | Inspect the actual generation consumer; use `stonecutterGenerate` for a required main-source dependency. |
| Unexpected alias | Replace the presence-based `no_short_extension` with `dev.kikugie.stonecutter.short_extension=false` to disable it. |
| Flag constant missing | `APPLY_PLUGIN_TO_NODES` became `AUTO_APPLY_PLUGIN`; property suffix `auto_apply_plugin` remains. |
| Tooling fails to load models | Check `schema` in `tree.json`, `branch.json`, `node.json` under `build/stonecutter-cache`. 0.10 uses schema 2; older data is schema 1. |

## Diagnose initialization and generated-root ownership [4]

A successful pin update can still expose ordering assumptions or obsolete source
wiring in a particular build. Treat these as separate failures, not permission to
replace every convention or suppress duplicate checks.

1. If discovery fails while reading node extras or flags, trace the first read and
   the controller or convention that initializes the value. Check the pinned
   plugin's initialization hooks and actual project evaluation order. Arrange the
   necessary initialization before that read using the build's supported mechanism;
   do not supply a default value merely to hide an uninitialized contract. Avoid
   blanket eager evaluation or adding cross-project cycles. Rerun discovery before
   the expensive matrix.
2. If resource processing reports a duplicate after the upgrade, inspect the
   effective source roots for the failing node in both active and inactive states.
   The 0.10 changelog expands processing beyond `src/{set}/`, subject to project
   and build-directory restrictions. A prior manual shared-root injection can now
   overlap a root already attached or transformed by the plugin. Trace the
   duplicated relative entry back to each producer; do not infer ownership from a
   directory name or hardcode a generated directory's hash.
3. Remove only a proven redundant injection, retaining generation dependencies,
   intentional version overrides and required sources. Do not blanket-exclude
   duplicate entries, delete generated assets, or drop a source set to obtain a
   green resource task. Distinct content at the same path needs an explicit
   ownership decision, not first-file-wins behavior.
4. Retry the failing resource task first, then rebuild the required matrix from
   both active positions. Compare packaged resource names and bytes with the
   baseline and intended shared/node-specific inputs. Include clean and incremental
   behavior, generated inputs and source archives where applicable: compilation
   success alone cannot establish that the resources or excluded source entries
   survived. Finish with the existing formatted round-trip and canonical-reset
   gates below.

These are diagnostic rules, not a universal `evaluationDependsOn` snippet or a
claim that every duplicate comes from Stonecutter. Initialization details depend on
the consuming build and pinned plugin; preserve existing correct wiring when the
observed source roots and packaged artifacts already match.

## Separate cleanup from required fixes

- Migrate predicate `dependencies` to `targets`. These are version comparisons, not Gradle dependency declarations.
- Controller `current` becomes `active`; node scripts still use `current`. Do not replace every occurrence.
- Replace controller `tasks.named` aggregation with `tasks.names` returning task paths. Do not mechanically change Gradle's own task API.
- The controller plugin block is redundant under default auto-application; retain the settings plugin. Keep explicit configuration where auto-application is disabled.
- Check whether a tool depends on `dev.kikugie:stonecutter-model` or `dev.kikugie:stonecutter-annotations`. Their Java 17 compatibility does not lower the Gradle plugin JVM floor.
- Custom handlers: check `ConfigurationRegistry` as the first strategy argument, document-based scanner creation and `JavaLikeCommentingStrategy`. Compare the pinned API before porting.
- Isolated Projects support in Stonecutter does not certify third-party plugins or cross-project configuration in your build.

## Patch checks: 0.10 → 0.10.1 [4][5]

| Regression | Check the observable result |
| --- | --- |
| Root-branch lookup | In a flat node script verify `check(sc.tree.node(sc.node.hierarchy) == sc.node)`. Include a named branch if the real tree has one. |
| Line scope captures later comments | Put an ordinary comment after a disabled statement; enable it, then invert. Only the intended statement should change state. Inspect both generated and shared sources. |
| Replacement at EOF | Compare the final token with and without a terminal newline. Check for a later valid match following a rejected overlap. Round-trip both directions. |
| Parallel configuration on Gradle 10 | Reproduce on the project's actual Gradle and parallel settings before removing serialization workarounds. Not an instruction to upgrade Gradle. |
| String matcher optimization | Benchmark representative clean and incremental builds separately. A matcher speedup is not an end-to-end build guarantee. |

Groovy additions on 0.10.1, not safe to assume on base 0.10:

```groovy
def props = stonecutter.properties
def parsed = stonecutter.current.parsed
assert 'mod.id' in props
assert props['mod.id'] == 'example'
assert parsed('>=1', '<3')
```

- Example assumes the declared property and a version within the interval. Multiple predicates must all match.
- `tree['']` selects the root branch; `tree[branch.getHierarchy()]` selects a branch. `tree.node(node.hierarchy)` resolves a node instead.
- Upstream `GroovyCompatibilityTest` also covers indexed flag reads/writes and `handlers.configure` with one extension or a list. Recheck Groovy DSL overload selection if moving between patches.

## Acceptance and rollback

1. Run switch, build and reset as separate invocations. Compare actual file changes with the original VCS state. Keep one-time formatting normalization separate from semantic edits.
2. Repeat a round trip after normalization. Require a zero unexpected diff including file-backed active state. A reset is not an undo command.
3. Build from each relevant active position. Check duplicate classes in overlays, resource entries, class-file targets, test discovery and artifact identities against baseline.
4. Recheck deleted generated files, incremental rebuilds, apostrophes, nested scopes and unmatched swaps before retiring workarounds. Do not assume a changelog item fixes every configuration.
5. On failure, isolate wrapper/JVM, plugin, DSL and transformation changes separately. Restore the last compatible pin and matching scripts and inputs together, preserving user edits.

## Sources

- [1] https://plugins.gradle.org/plugin/dev.kikugie.stonecutter
- [3] https://stonecutter.kikugie.dev/blog/changes/0.9
- [4] https://stonecutter.kikugie.dev/blog/changes/0.10
- [5] https://codeberg.org/stonecutter/stonecutter/commit/4249ee81211a588e47c16f08381a197e6b75ab23
