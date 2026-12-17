---
name: modrinth-api
description: Query Modrinth metadata and verify pinned downloads.
license: MIT
metadata:
  author: "SirEdvin"
  version: "1.1.1"
---

# Modrinth API v2

Use `https://api.modrinth.com/v2` for public project discovery, compatible version
selection, source URLs and download metadata. This is not Modrinth Maven or a
publishing workflow. Public project/search/version reads need no token; private
or user-specific **read** endpoints can require authentication too.

## Safe workflow

1. Send an identifying `User-Agent` on every API request. Use timeouts, check HTTP
   status, and respect `X-Ratelimit-Limit`, `Remaining`, and `Reset` headers; on
   429 wait for the documented reset rather than repeatedly retrying. The documented
   default is 300 requests/minute per IP, not a guaranteed allowance.
2. Search with JSON-encoded, URL-encoded facets. Inner arrays OR terms; outer
   arrays AND groups. Search pagination uses `limit` and `offset` (maximum 100
   hits per request); deduplicate by project ID and verify requested totals.
3. Fetch full projects to read nullable `source_url`, license and project
   compatibility metadata; read dependencies from individual versions. Search hits do not contain `source_url`.
4. Query versions with JSON arrays for `loaders` and `game_versions`. Confirm completeness against the deployed API; the static v2 reference and route source differ on pagination. Never treat `limit=1` as release selection.
5. Filter locally by project, allowed status, release channel, loader and game before ranking parsed publication instants. Require explicit permission for archived pins.
6. Classify **all** files. Validate the runtime candidate’s purpose, not just its primary flag. Separately lock and place required resources. Never construct download URLs.
7. Lock project/version IDs, target, filename, size, SHA-512, side, companions and resolved dependency identities and hashes. Recheck against the original lock, not just new metadata; stop on drift pending explicit re-resolution. Check optional, incompatible and embedded edges and licensing. Matching metadata does not prove runtime compatibility or safety.

## Auth and action boundaries

Public reads should omit `Authorization`. For authorized private reads or writes,
use the endpoint's required PAT/OAuth scopes and account permissions. Keep tokens
in secret storage, never URLs/logs/commits, and never forward them to CDN/source
hosts. A GET is not automatically public; a read-only task must not create,
modify, follow, upload or publish anything. Seek explicit authorization for writes
and read back the exact target after a requested mutation.

## Progressive reference

[Endpoint contracts and safe query examples](references/api-v2-workflows.md)
contains executable read-only curl examples, file-verification rules, official
sources and endpoint-specific verification guidance. API v2 tag endpoints have distinct
schemas; do not treat all responses as objects with a `name` field or infer v3
fields from a moving docs page. Handle 401/403/404/410 and empty arrays explicitly.
