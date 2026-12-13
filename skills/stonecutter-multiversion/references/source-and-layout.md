# Source syntax, resource processing and file eligibility

## Choose the smallest delta [18][19][20]

- Isolated code differences: conditions. Repeated fragments: registered swaps. Reversible literal renames: string replacements. Whole version-only classes on 0.10.x: conditional file disabling.
- Register booleans with `constants`, compared library versions with `dependencies` on 0.9.8 or `targets` on 0.10.x. The implicit version target defaults to `minecraft`.
- Use explicit scopes for multi-line edits; review output on both sides of each boundary. Never edit generated output as the fix.

```java
//? if >=1.21 {
newApi();
//?} else
/*oldApi();*/

//? if fabric && minecraft: >=1.21
fabricOnly();
```

- This represents a modern Fabric active state. The second condition needs a registered `fabric` constant. Explicit `minecraft:` keeps the receiver clear when multiple targets are involved.
- Compare with `=`, `!=`, `<`, `>`, `<=`, `>=`, `~` (major/minor) or `^` (major); combine using `!condition`, `&&`, `||` and parentheses. Check actual prerelease cases rather than comparing version strings lexically.
- On 0.10.x `>=1.21` excludes `1.21-rc1`; `>=1.21-*` admits prereleases of that boundary. This suffix is for semantic predicates, not project names, arbitrary strings or loader wildcards.
- In a Kotlin node script use `sc.current.parsed >= "1.21"`. For 0.10.x use `sc.current.parsed(">1.20", "<1.22")` for conjunction. In Groovy keep `.matches(...)` unless the 0.10.1 call operator is available.
- On 0.10.x Kotlin `current.parsed in "1.20"..<"1.22"` requires the Stonecutter receiver or `import dev.kikugie.stonecutter.util.contains`. `..` includes the upper endpoint; `..<` does not.[23]

## Scope boundaries

| Form | Extent |
| --- | --- |
| `//? if condition {` … `//?}` | Explicit block |
| `//? if condition` | Next nonempty line or captured logical unit |
| `//? if condition >>` | Next whitespace-delimited segment |
| `//? if condition >> 'token'` | Up to but excluding the token |
| `//? if condition >>+ 'token'` | Through the token |

- Chain with `else`, `elif` or `else if`. On 0.9.x explicitly close every branch before the last. On 0.10 an immediately adjacent line or lookup continuation can omit the closing brace. Do not extrapolate to arbitrary intervening code.
- On 0.10 a captured comment is a unit, potentially spanning lines. A line scope can include a nested statement separated only by whitespace. Use braces when the scope would surprise a reviewer.
- 0.10.1 fixes over-capture of following comments. Check a disabled line followed by a separate explanation: enabling the statement should leave the explanation commented.
- Missing lookup targets on 0.10 warn and leave the unmatched operation ineffective. Inspect warnings after renames, even when the build passes.
- Disabled scopes are still parsed and updated on 0.10. Remove stale conditions for dropped nodes. Closed scopes and nested placeholder formatting may normalize during the first switch; separate formatting from behavior.

## Swaps and replacements [4][17][20]

- `//$ my_swap` consumes the selected scope and substitutes a registered value. Use `swaps["my_swap"]` in preprocessing configuration, with values chosen per node.
- Parameterized swaps accept arguments after the ID. Check placeholder numbering, quoting and argument order; text needed after substitution belongs outside the consumed scope.
- A small local alternative can use `//$ if >=1.21 '.method1()' else '.method2()'` on both lines. Do not nest directives inside swap payloads; 0.10 ignores them with a warning.
- Both lines support scoped local replacements. On 0.10 use `//~ if >=1.21 'A' -> 'B' as id` and later `//~ !id` for a named region. `as _` cannot be disabled later.
- For filtering, ambiguity, direction, Perl syntax and overlapping rules see [controller and replacements](controller-and-replacements.md). Preview composition is not stable behavior.

## Default handler inventory [5][21]

| Style | 0.9.8 | Added in 0.10.x |
| --- | --- | --- |
| Java-like | `java`, `scala`, `sc`, `groovy`, `gradle`, `json5` | — |
| Kotlin nested comments | `kt`, `kts` | — |
| Shaders | `fsh`, `vsh` | `glsl` |
| Hash comments | `cfg`, `aw`, `accesswidener`, `ct`, `classtweaker`, `yml`, `yaml` | `toml`, `properties` |
| XML-style | — | `xml`, `html`, `htm`, `xhtml`, `svg`, `xsd`, `xsl` |
| Replacements only | — | `json`, `mcmeta`, `txt`, `md`, `csv` |

- `.json` is not `.json5`. A replacements-only handler does not make comment directives legal in JSON. Validate both the loader input and packaged result.
- On 0.9.8 `.properties` is not processed by default despite FAQ examples. Use `stonecutter handlers { inherit("aw", "properties") }` for hash comments. Revisit this on upgrade.
- Prefer inheriting compatible syntax to a custom scanner. On 0.10.1 Groovy `stonecutter.handlers.configure(['kt', 'kts']) { ... }` accepts an extension list. Keep custom strategies version-matched.
- Processed 0.10 inputs must be UTF-8. Unset `line_separator` preserves line endings. Check final newline differences before attributing a diff to semantics.

## Three different kinds of filtering

1. Skip preprocessing, preserve the input: on 0.9.x use `stonecutter.filters.exclude("java/com/example/Bad.java")` relative to the source set. On 0.10 use `stonecutter.files.exclude("com/example/Bad.java")` relative to each source directory.
2. Omit a file from a particular build: on 0.10 use `files.disable` inside the node's Stonecutter block. True disables; false re-enables.
3. Limit a single replacement: `include` and `exclude` on that replacement, not on the entire source pipeline. Test matching and nonmatching files.

```kotlin
stonecutter {
    files.disable(current.parsed < "1.21", "com/example/compat/")
}
```

- A disabled comment-capable source can remain on disk with `stonecutter-disabled`. Check the compiled class and JAR, not merely file existence. Do not use this as a consumer-side override exclusion.
- The wiki warns against file-level includes, while 0.10.1 `StonecutterFiles` exposes `include`. Do not rely on an error: a build may succeed while changing which inputs are transformed. Prefer explicit exclusions and verify outputs.
- Match patterns across main, client, test and resource roots. On 0.10 even custom source directories outside `src/` may qualify when inside the node project but outside its build directory.

## Early loader inputs

- Use `sc.process(input, output)` only for early consumers that cannot wait for normal processing. Avoid paying manual processing cost for every file.
- For Loom interface injection point `loom.fabricModJsonPath` at valid shared JSON. Keep placeholders syntactically valid before expansion.
- For access wideners and transformers trace the actual consumer and its generation dependency. Compare the path consumed by the loader with the packaged resource.

## Verification

Invoke `./gradlew build` through `terminal` after a separate switch. Use `read_file` on the generated counterpart and inspect both JARs. Repeat in the reverse active state; check the intended class is present only where supported.

## Sources

- [4] https://stonecutter.kikugie.dev/blog/changes/0.10
- [5] https://codeberg.org/stonecutter/stonecutter/commit/4249ee81211a588e47c16f08381a197e6b75ab23
- [17] https://stonecutter.kikugie.dev/wiki/v2/reference/syntax/replacements
- [18] https://stonecutter.kikugie.dev/wiki/v2/reference/syntax/conditions
- [19] https://stonecutter.kikugie.dev/wiki/v2/reference/syntax/scopes
- [20] https://stonecutter.kikugie.dev/wiki/v2/reference/syntax/swaps
- [21] https://stonecutter.kikugie.dev/wiki/v2/reference/gradle-api/custom-formats
- [23] https://stonecutter.kikugie.dev/wiki/v2/reference/gradle-api/version-operations
