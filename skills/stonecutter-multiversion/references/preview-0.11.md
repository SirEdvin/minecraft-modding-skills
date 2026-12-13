# 0.11-alpha.1 only: catalogs and replacement composition

## Entry gate [7][9][10][11]

- This is a snapshot-channel preview, not part of 0.10.1. Recheck both metadata feeds before use. Do not select by sorting a combined version list.
- Use only for an explicitly requested preview or to review a project already pinned to it. Keep the stable build and its outputs available for comparison.
- Keep Java 25 and Gradle 9.7+ as the starting point for this alpha. Verify the actual wrapper, daemon, loader plugins and convention builds together.
- The 0.11 changelog repeats the Groovy additions and fixes also shipped in 0.10.1. Do not migrate just to fix a root-branch lookup, adjacent comments, parallel configuration or an EOF replacement.
- Compare behavior even without adopting the catalog DSL: existing string rules may now produce different bytes.

## Isolated settings experiment

In a disposable project use `write_file` for these inputs. In an existing build preserve its repository policy and plugin management. The preview needs access to the snapshot repository during **plugin resolution**, not just in a node's dependencies.

```kotlin
pluginManagement {
    repositories {
        maven("https://maven.kikugie.dev/snapshots")
        gradlePluginPortal()
    }
}
plugins { id("dev.kikugie.stonecutter") version "0.11-alpha.1" }
stonecutter.create(rootProject) {
    version("1-fabric", "1")
    version("2-fabric", "2")
    version("3-fabric", "3")
    vcsVersion = "1-fabric"
}
```

Set `stonecutter active "1-fabric"` in `stonecutter.gradle.kts`. These are synthetic project names, not loader installations.

## Default catalog [7][11]

- `gradle/libs.stonecutter.toml` is optional and separate from Gradle's normal catalog. Its presence registers the `libs` catalog under the Stonecutter extension.
- Use `sc.libs` in node builds, not the unrelated bare `libs` accessor.
- The override key defaults to `sc.current.version`, not the project identifier. Different loaders with the same logical version share this key unless remapped.
- Put common fallbacks in `[versions]`. Quote dotted version keys in TOML so they stay one table key.

```toml
[versions]
mc = "0"
[overrides."1"]
mc = "1.0"
[overrides."2"]
mc = "2.0"
```

Check the dispatch in `build.gradle.kts` before wiring any actual dependencies:

```kotlin
plugins { java }
val actual = sc.libs.versions.mc.get()
check(actual == mapOf("1" to "1.0", "2" to "2.0", "3" to "0")[sc.current.version])
```

- Project `3-fabric` exercises the fallback. Removing the base `mc` entry would leave it without a usable version, not inherit the value for `2`.
- For library/plugin aliases, use `version.ref` to point to a version key. An override changes a referenced version, not an arbitrary inline dependency declaration.
- A key defined only by other nodes' overrides can have a generated accessor but still fail on access. Test every consumer, not just accessor compilation.
- `.gradle/stonecutter/` contains derived catalog data. Do not commit it or use its placeholder values as evidence of resolution.

## Selection order and failures [7]

1. An explicit `remap(project, key)` wins by **project name** even when a mapping function is present.
2. Otherwise `remap { branch, node -> ... }` chooses a key when configured. Returning `null` opts out of overrides and uses the base, not implicit version lookup.
3. Without remapping, use the logical version. A missing implicit table is fine if a usable base exists.
4. A non-null explicit or computed key without its table is an error. Do not install a blanket mapping for every branch unless every selected table exists.

Example in the settings `stonecutter` block for a different matrix, with matching tables already defined:

```kotlin
catalogs.named("libs") {
    remap { branch, node -> if (branch == "forge") "${node.version}-forge" else null }
    remap("1.21.1", "1.21")
}
```

- For a custom catalog, `stonecutter.catalogs.create("remote")` accepts `from(file("overrides.toml"))` or `from("com.example:remote-catalog:1.0.0")`. The latter is illustrative; use a real approved Maven coordinate and repository.
- Supply at least one source. Later sources overwrite matching entries; inspect the effective table after layering. Do not expect deep merging of an individual alias.
- Override entries should be version strings, not nested rich-version tables. Check conflicting aliases and absent files before troubleshooting a loader resolution error.
- For edge cases inspect `StonecutterCatalogBuilderImpl.select`, `StonecutterCatalog` and upstream `CatalogTest` fixtures at the reviewed revision.

## Replacement compatibility [7][11]

- Stable 0.10 supports ordinary chains where a result is another complete key. The preview can compose **across** a changed boundary and **inside** replacement output.
- Diagnostic: with forward `AB → AC` and `CD → CE`, compare inactive text `ABD`. Expect `ACD` on 0.10.1 versus `ACE` on this alpha. The first rewrite creates a new match with the untouched suffix.
- Test the mirror case where the new match starts before the rewritten region. Check strings embedded in a larger result, adjacent identifiers, package names, metadata and EOF with and without newline.
- Recursive expansion can produce `Non-terminating replacement`. The expansion guard can reject a large terminating chain too. Simplify the rules, narrow their scope or use an explicit swap.
- Do not extrapolate these string semantics to Perl or regex. Verify reverse paths separately and require a second clean round trip.
- Upstream also changed scanning, parser reuse, line separators, file matching and worker state sharing. Measure real clean and incremental builds before promising a performance win.

## Verification

Invoke `./gradlew build` through `terminal`. Check the expected catalog value on every node, then compare the inactive generated resources against the stable baseline with `read_file`. An active node reads shared inputs; refresh or switch separately before comparing its output. A synthetic catalog check proves neither remote dependency availability nor loader compatibility.

## Sources

- [7] https://codeberg.org/stonecutter/stonecutter/commit/76bc0b577aa8ec5cf09dce8c05a33d9c75851937
- [9] https://maven.kikugie.dev/releases/dev/kikugie/stonecutter/maven-metadata.xml
- [10] https://maven.kikugie.dev/snapshots/dev/kikugie/stonecutter/maven-metadata.xml
- [11] https://stonecutter.kikugie.dev/blog/changes/0.11
