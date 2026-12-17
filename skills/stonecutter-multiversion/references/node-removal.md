# Removing a version or loader without stranding a tree

## Determine exactly what is being dropped [13][22]

- Distinguish a logical Minecraft version, a flat project such as `1.21.1-fabric`, a branch membership and a whole tree. A loader-only removal must not remove sibling loaders.
- Search for the project name, logical version and loader. Inspect settings, serialized setup, implicit and explicit inheritance, template redirects, `vcsVersion` and every affected controller.
- Record `versions/<project>/` overrides, native and structured properties, Java settings, dependencies, catalogs, access files, fixture metadata, publication selectors and CI matrices.
- Trace conditions, target versions, constants, swaps, replacement directions, file disabling and shared resource filters. Check adjacent version boundaries too.
- Record the current active project or backing file and VCS selection per tree. A detached controller is not a request to attach a node.
- In a trusted checkout invoke:

```bash
git status --short
./gradlew projects
./gradlew tasks --all
```

Save the paths, switch tasks and expected production artifacts. Stop before destructive changes if there are unrelated edits in the affected inputs.

## Move state before registration

1. Choose a retained project ID in each affected tree, not a logical version shared by several IDs. Verify it is actually registered.
2. While the old registration still exists, switch to the retained ID. Use the qualified controller task when other trees should remain untouched. Verify the effective active ID and live source before proceeding.
3. If the VCS project is departing, set `vcsVersion` or data-file `vcs` to a retained ID.
4. Reset the affected attached controller to that selection. Check the effective ID again before building or deleting registrations. Review the canonical source rewrite apart from deletions.

For a single root tree retaining `1.20.1`, use discovered tasks:

```bash
./gradlew "Set active project to 1.20.1"
```

Verify the switch selected `1.20.1`, then correct the VCS selection and reset:

```bash
./gradlew "Reset active project"
```

Stop if the effective selection or live sources do not match `1.20.1`. Only then build in a separate invocation:

```bash
./gradlew build
git diff
```

## Recover a stranded tree

- `VCS project '…' doesn't match any registered subproject` on 0.10.x indicates a stale reset target. Earlier builds can say `VCS version`.
- `Version '…' is not registered` can then surface from the controller. Fixing VCS alone does not repair the active literal.
- Gradle must configure before it can switch. Prefer restoring the declaration temporarily, then repeat the ordered steps. Otherwise correct **both** stale selections, including a file-backed one, to retained project IDs before running `Refresh active project`.
- Inspect the refreshed source state; a manual literal change alone does not transform files. If no node remains, this is a tree retirement, not a routine switch.

## Remove registrations precisely

- Remove only the intended entries from `version`, `versions`, `branch` or the setup file. Re-evaluate `inherit` and wildcard membership. Deleting a local definition can expose an inherited one.
- Remove associated `buildFileName` redirects and per-node settings loops. Protect common nodes still referenced by a retained loader.
- Rediscover projects and tasks. A qualified leaf should disappear; a switch task can legitimately remain if another branch or tree still owns that ID.
- Compare actual paths with the saved set minus the requested removals before touching directories.
- Inspect each obsolete directory for unique implementations or user files. Migrate still-needed content before removing obsolete tracked inputs within scope. An orphaned directory may be silently ignored.
- Remove node-only plugin pins, tools, properties and templates only after proving no surviving consumer. A Gradle build JVM can still be required after dropping a game version.
- On the preview, check remaps and catalog fallbacks before removing an override table. A different loader may share the same logical key.
- If one project remains, fold a sole same-path override into shared sources where appropriate. Check duplicate classes in the active state.

## Simplify preprocessing without losing behavior [4][17]

1. Evaluate each candidate predicate against every surviving node, including loader and target constants. Keep mixed boundaries even when the version named in the condition was dropped.
2. For an always-true clause retain its body; for always-false remove the dead body. Check the entire chain, not each `elif` in isolation.
3. Re-evaluate line and lookup scopes after deleting surrounding markers. On 0.10 even disabled code can contain a fatal unresolved identifier.
4. Materialize the correct swap text before deleting its registration. Remove unused constants and targets only after their last reference is gone.
5. A constant false replacement direction means **reverse**, not off. Verify the canonical spelling in every affected region for either fixed direction, including resources, before removing a rule.
6. Re-check named activation, nested rules and exclusions. A second switch round trip should not introduce new changes.

## CI and release consequences

- Update matrices, active-state loops, JDK setup, caches, compatibility metadata and support tables. Check required status names; do not silently weaken branch protection.
- Recompute binaries and sources per remaining publication. Compare the dry-run task graph and the actual attachment selection independently.
- Keep previously published tags and assets intact. Record the support change rather than deleting historical references.
- Classify remaining search hits: valid sibling project, surviving boundary, shared dependency or historical mention. A blanket zero-match rule is unsafe.

## Verification

Negative control in a disposable copy: place a commented `stonecutter active "1.19.4"` before the live literal. The uniqueness check must reject both matches before switching. Remove the decoy, then check the retained ID after both switch and reset.

Compare `./gradlew projects` with the original inventory minus exactly the intended paths. Then build and run the surviving test suites from relevant active states, restore the intended canonical state and inspect the planned diff. A changed checkout need not be clean before commit; it must contain no unexplained switch churn.

## Sources

- [4] https://stonecutter.kikugie.dev/blog/changes/0.10
- [13] https://stonecutter.kikugie.dev/wiki/v2/reference/gradle-api/data-driven-setup
- [17] https://stonecutter.kikugie.dev/wiki/v2/reference/syntax/replacements
- [22] https://stonecutter.kikugie.dev/wiki/v2/reference/gradle-api/project-model
