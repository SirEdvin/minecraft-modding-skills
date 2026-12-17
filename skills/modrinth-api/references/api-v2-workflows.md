# Modrinth v2 read workflows

## Endpoint map

All paths below are relative to `https://api.modrinth.com/v2`.

| Need | GET path / interpretation |
|---|---|
| Search | `/search`: `query`, `facets`, `index`, `limit`, `offset` |
| Project | `/project/{id-or-slug}`: full metadata, nullable `source_url` |
| Batch projects | `/projects?ids=<JSON-array>` |
| Project versions | `/project/{id-or-slug}/version`: `loaders`, `game_versions`, `featured`, `include_changelog`; verify pagination on the deployed version |
| Exact version | `/version/{id}` |
| Batch versions | `/versions?ids=<JSON-array>` |
| Categories | `/tag/category`: category objects |
| Loaders | `/tag/loader`: loader objects |
| Game versions | `/tag/game_version`: objects use `version`, not generic `name` |
| Licenses | `/tag/license`: objects include `id` and `name` |

Project/version IDs are opaque base62 identifiers (normally eight characters);
preserve them exactly. Slugs can change. File identity is a hash, not a required
`files[].id` field. If present, keep it as optional metadata. Avoid freezing a moving API's exhaustive field enums into a
client: preserve unknown fields and consult the endpoint schema. Legacy v2 side
fields and newer environment metadata need explicit interpretation, not a blind
mapping to Packwiz `side`.

## Executable public reads

Requires curl and Python 3.12+. Replace the identifying UA with your application identity.
`--get --data-urlencode` prevents raw JSON square brackets being interpreted as
curl URL globbing. `--fail-with-body` requires curl 7.76+; check the installed
version or use `--fail` on older clients.

```bash
UA='your-application/1.0 (your-public-contact-url)'
curl --fail-with-body --silent --show-error --max-time 30 --get   -H "User-Agent: $UA"   --data-urlencode 'query=modmenu'   --data-urlencode 'limit=5'   --data-urlencode 'facets=[["categories:fabric"],["project_type:mod"],["versions:1.21.1"]]'   'https://api.modrinth.com/v2/search'

curl --fail-with-body --silent --show-error --max-time 30 --get   -H "User-Agent: $UA"   --data-urlencode 'loaders=["fabric"]'   --data-urlencode 'game_versions=["1.21.1"]'   --data-urlencode 'include_changelog=false'   'https://api.modrinth.com/v2/project/modmenu/version' --output versions.json
```

Run the commands above in a new private directory; stop on HTTP or curl failure. The [static reference](https://docs.modrinth.com/api/operations/getprojectversions/) omits pagination, while [v2 route source](https://github.com/modrinth/code/blob/1c8bf7f5b149a2d8f7a0ac9b72f4e0d6e499ed13/apps/labrinth/src/routes/v2/versions.rs) supports `limit`, `offset` and `version_type`. Do not infer deployment from source. If paged, collect all pages, check for drift and deduplicate by exact ID before saving the combined array. If completeness is uncertain, report only the best observed candidate.

For Mod Menu on Fabric 1.21.1, filter before ranking. Adapt the verified project ID, loader, game and channel together. Compare instants with offsets and exact fractions; break equal timestamps by opaque version ID. Archived versions need explicit historical selection.

```python
import json, re
from datetime import datetime
from decimal import Decimal
from pathlib import Path

def rank(v):
    stamp = v["date_published"]
    m = re.fullmatch(r"(\d{4}-\d\d-\d\dT\d\d:\d\d:\d\d)(\.\d+)?(Z|[+-]\d\d:\d\d)", stamp)
    if not m:
        raise ValueError("expected a timezone-aware publication timestamp")
    return datetime.fromisoformat(m[1] + m[3]), Decimal(m[2] or "0"), v["id"]

versions = json.loads(Path("versions.json").read_text(encoding="utf-8"))
candidates = [v for v in versions if v["project_id"] == "mOgUt4GM"
              and v["version_type"] == "release" and v["status"] == "listed"
              and "fabric" in v["loaders"] and "1.21.1" in v["game_versions"]]
if not candidates:
    raise SystemExit("no listed compatible release")
print(json.dumps(max(candidates, key=rank)))
```

Resolve once. [Metadata can change](https://docs.modrinth.com/api/operations/modifyversion/) and [files can be added](https://docs.modrinth.com/api/operations/addfilestoversion/). Lock the project ID, version ID, game, loader, eligibility, dependency edges and resolved pins. For each selected artifact and required companion store its role, side, destination, filename, size and SHA-512. On replay compare `/version/{id}`, file inventory and downloaded bytes with that original record. Stop for explicit re-resolution on missing files, changed metadata or digest mismatch; never silently refresh a lock.

## Downloads and verification

Only download when requested. Use the exact API file URL and an explicit safe
output basename in an empty staging directory. Reject absolute paths, `..`, slash
or backslash in remote filenames, and refuse overwrites. Require HTTPS and review
redirect destinations; send no API authorization to downloads. Check HTTP success,
expected size and SHA-512 over the downloaded bytes before making the staged file
available to a launcher/build. Delete or quarantine mismatches. A matching hash
proves agreement with the expected digest, not publisher trust or redistribution rights.

Prefer the primary file; if absent the API permits the first file as a fallback,
but verify it is the desired runtime artifact, not sources/dev/javadoc/signature
or a required resource pack. If multiple candidates remain, report ambiguity
rather than silently choosing one. Platform upload validation is not a substitute
for local integrity checks or malware/compatibility review. Inspect [file roles](https://github.com/modrinth/code/blob/1c8bf7f5b149a2d8f7a0ac9b72f4e0d6e499ed13/apps/labrinth/src/models/v3/projects.rs#L1506-L1534). Place required resource packs separately in the appropriate resource-pack location and verify activation; keep optional packs opt-in. Do not assume [Packwiz selection](https://github.com/packwiz/packwiz/blob/dfd8b68a4796c763e25bad50265ea1f1233e24f1/modrinth/install.go#L368-L378) includes companions.

## Selected response fields and bulk discovery

Keep project `id`, `slug`, `title`, `description`, Markdown `body`, `license`,
`source_url`, `issues_url`, `wiki_url`, `discord_url`, `donation_urls`, `gallery`,
`loaders`, `game_versions`, and `versions` distinct. Nullable links do not prove
closed source; inspect licensing and project documentation. Do not assume the
project version-ID array is ordered for your release policy.

Version records provide `id`, `project_id`, `version_number`, `date_published`,
`version_type`, `loaders`, `game_versions`, `dependencies`, and `files`. Dependency
entries can identify a project, an exact version, or an external filename; inspect
`dependency_type` rather than treating all entries as mandatory downloads. File
records expose `url`, `filename`, `size`, `hashes`, `primary`, and nullable
`file_type`; a file ID may be present but never replaces digest verification.

Search hits use `project_id`, `follows`, `versions`, `latest_version`, and
`date_modified`, whereas full projects use `id`, `followers`, `game_versions`,
and `updated`. These are different schemas, not interchangeable field aliases.
For bulk source discovery, page search using `offset`/`limit`, deduplicate project
IDs, then URL-encode a JSON ID array for `/projects` and join results by `id`,
not response position. Preserve null `source_url` values and report missing IDs.

Use `/tag/donation_platform` for donation-platform values. Category and loader
objects differ from game-version (`version`) and license (`id`, `name`) objects.
Read valid facets from the current search contract; inner groups are OR and outer
groups AND. Keep loader, game version, category, project type, license and side
filters separate when each condition is required.

The staging base `https://staging-api.modrinth.com` is a distinct environment,
not a production mirror or a safe target for unrequested writes. Do not transfer
production credentials or assume production IDs exist there.

## Official sources

- [Official API overview, auth, rate limits and UA](https://docs.modrinth.com/api/).
- [Project version query contract](https://docs.modrinth.com/api/operations/getprojectversions/).
- [Search contract](https://docs.modrinth.com/api/operations/searchprojects/).
- [Public Mod Menu metadata](https://api.modrinth.com/v2/project/modmenu) and its
  Fabric 1.21.1 version list were exercised without credentials during this audit;
  no artifacts were downloaded and no writes were issued. Results are dynamic,
  not a permanently pinned fixture or fabricated example response.
