# Migration evidence and release contracts

## Choose a release line [1][8][9][10]

- Check the portal, release metadata and snapshot metadata separately. Record the effective plugin pin, proposed target, review date and implementation commit. The highest version in a combined list may be experimental.
- Check the version's module metadata for `org.gradle.jvm.version` and its source for the Gradle floor. A template's wrapper and a loader's Java toolchain are not the plugin's minimums.
- Read intervening changelogs, including reversions before release. If rendered wiki tabs collapse versions, use the matching `_versions` files under `docs/wiki/v2/` in the documentation repository.[6]
- For a source inspection distinguish published artifacts from branch tips. For a build distinguish synthetic Gradle probes from loader, game and release validation.

## Reconstruct the migration baseline

1. Pin each old game line to a known revision. Map modules to branches and nodes by settings and effective loader, not names alone.
2. Inventory production sources, resources, metadata, access files, test fixtures and publishing logic separately. Count matched, changed, added and removed paths programmatically using `execute_code`.
3. Resolve the effective input tree for every node. Include inactive generated files and overrides; do not compare only shared active text. Check source archives too.
4. Identify every semantic change independently of conditional formatting. Cover each behavior difference on an affected node. Do not remove loader behavior merely to make a unit test pass.
5. Keep old Maven coordinates, capabilities, dependencies, JVM/loader attributes, published variants, fixtures and source artifacts unless the migration explicitly changes the public contract.
6. Compare effective POM, Gradle module metadata and production archives, not just filenames. Give internal projects unique identities even where public coordinates must stay stable.

## Verify generation and resource inputs

- Switch and build separately. Verify a branch that imports common sources depends on the right common generation task, especially when inactive.
- A same-path override can require exclusion of the shared copy from Java, Kotlin, resource and aggregate source views. Exercise the override node both active and inactive.
- For access wideners and transformers verify which path the loader artifact task consumes. Preserve generation dependencies. Serialize only proven conflicting consumers.
- Ensure expanded metadata depends on the full expansion map and the script supplying it. Change one input in an isolated copy, rebuild **without** `clean` or `--rerun-tasks`, and inspect the resulting descriptor.
- Compare contents after reverting that input. An up-to-date task can still have undeclared inputs. A clean-only pass hides invalidation failures.
- Check generated mixins, nested JARs, class tweakers, language files and loader entrypoints in the production binary. Resource transformations can differ between source and distribution.

## Preflight runtime authorization

1. List each required game/loader node and runtime mode: client, integrated server, GameTest server or ordinary dedicated server. Record which acceptance criterion each run can establish; a passing GameTest is not automatically a replacement for an explicitly required ordinary-server startup.
2. Resolve the effective run directory from the actual task configuration before launching. Loader and convention plugins can override a requested working directory. Keep disposable worlds and server settings isolated from user saves and other projects. For local server smoke tests, configure loopback binding and a non-conflicting port in the effective configuration unless broader access is explicitly authorized. Verify the actual listener rather than assuming a requested working directory applied the settings, and verify that the owned server and listener have stopped after the test.
3. Check for explicit operator authorization covering the intended server scenario and any acceptance action. A request to build or test, possession of a server download, or an `eula=true` file alone does not establish that authority. Preserve the approval's scope in the private handoff; do not infer it from another project's files.
4. Never copy EULA acceptance from a different run directory or write acceptance merely to clear a startup failure. If existing acceptance is used, verify its provenance and that the operator's approval covers this run. If that cannot be established, leave the acceptance state unchanged and report the decision needed. This is an agent-authorization rule, not an interpretation of the license's legal scope; direct the operator to the [official server instructions](https://www.minecraft.net/en-us/download/server) and linked terms.
5. Inspect the selected loader's documented test mode rather than changing flags or patching code to evade an acceptance prompt. A native test runner's different startup behavior does not grant permission for a separate ordinary-server run. Report exactly which modes ran and which remain unverified.
6. When unattended approval is unavailable, preserve the tested checkpoint and mark the affected runtime gate blocked. Continue only independently authorized checks; do not repeatedly relaunch the same blocked server, silently weaken acceptance, or claim that removing a temporary acceptance file retroactively authorizes a prior run.

## Check the test harness before trusting green output

- Inspect each test source set, matching main outputs, fixture dependencies, loader registration, mixin metadata and mandatory runtime mods. Compile classpath presence does not establish runtime loading.
- Derive native fixture dependency ranges from central library versions. A stable floor such as `[2.0.0,)` can reject `2.0.0-rc.1` during bootstrap. Fix the declared range; do not bypass validation.
- Isolate or archive previous reports. Require a new report from the current invocation, nonempty executed cases, zero unexpected failures/errors, and counts consistent with the cases. Count optional skips separately.
- Treat `NO-SOURCE`, skipped suites, stale reports and startup exits without discovery separately from passes. A launcher exit code alone is insufficient.
- Run discovered client, dedicated-server and GameTest tasks with bounded timeouts. Read only relevant log excerpts. Report what did not run.
- Keep cheap Gradle configuration probes distinct from runtime acceptance.

## Verify shared convention plugins

1. Build the candidate with its own wrapper. A composite can accidentally run it under an incompatible consumer Gradle version.
2. If a local publication is authorized, isolate it to a disposable file-based Maven repository. Inject that repository and the candidate pin only into a disposable consumer.
3. Check plugin resolution and the consumer's effective tasks, metadata and archives. Do not commit machine-local repositories or change the toolkit wrapper merely to work around a composite.
4. Do not pin normal consumers to unpublished candidates. Check existing public versions per game line before recommending adoption.

## Inventory releases before invoking anything public

- Derive expected library × game version × loader tuples from live registration and publication filters. Include source artifacts separately where promised. A common artifact may have its own coordinates.
- Record each expected tuple, task path, output provider, local file, intended attachment name, destination, tag and digest. Require unique filenames wherever destinations flatten paths.
- Read the actual release task and attachment selection. A root plugin or `buildAndCollect` task is not proof every leaf is uploaded.
- Invoke `./gradlew tasks --all`. For a known trusted task, use Gradle's `--dry-run` before any authorized publication. Configuration still runs; this is not a sandbox.
- Treat configuration failure as an unverified graph, not an absent task or a retroactive failure of an earlier migration. Diagnose the first exception before repeating probes.
- Compare graph coverage **and** resolved attachment files. A dry run executes neither a real build nor an upload; it cannot establish asset contents.

## Select the production archive

| Toolchain | Candidate to verify |
| --- | --- |
| Remapping Fabric | `remapJar` and appropriate remapped sources |
| Non-remapping Fabric from 26.1 | `jar` and `sourcesJar` |
| Loom compatibility shim | `loomx.modJar` and `loomx.modSourcesJar` |
| Legacy ModDevGradle Forge | Inspect `reobfJar`; `jar` can be a development output |
| NeoForge | Inspect `jar` and actual outgoing production variant |

- Verify real providers and publication variants over this table. A development JAR under `build/devlibs` is not interchangeable with the reobfuscated production output in `build/libs`.
- Check loader descriptors and nested dependency versions. Manifest node/plugin attributes, when enabled, establish provenance but not loader compatibility.
- Check centralized version properties, live branch tips, remote tags, pre-existing releases and post-tag hotfixes. Never silently reuse versions, replace assets or publish on the strength of a review request.
- Confirm ambiguous destination or version with the user. After explicit publication read back each exact release, asset list and digest against the selected local archive. Treat Maven and mod-hosting destinations independently.
- Distinguish migration acceptance, current checkout buildability, release-graph coverage and actual remote publication in the handoff.

## Sources

- [1] https://plugins.gradle.org/plugin/dev.kikugie.stonecutter
- [6] https://codeberg.org/stonecutter/docs/commit/9fcc1ea0201e7d9c88c234fbaec04af9ebc98984
- [8] https://plugins.gradle.org/m2/dev/kikugie/stonecutter/maven-metadata.xml
- [9] https://maven.kikugie.dev/releases/dev/kikugie/stonecutter/maven-metadata.xml
- [10] https://maven.kikugie.dev/snapshots/dev/kikugie/stonecutter/maven-metadata.xml
