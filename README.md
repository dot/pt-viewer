# pt-viewer

Read-only search & viewer for PivotalTracker export data, so past ticket
history stays referenceable (and permalinkable from Linear) after
PivotalTracker's shutdown.

- **packages/importer** — CLI that parses a PivotalTracker CSV export and
  builds the SQLite database / D1-compatible SQL dump. See
  [docs/pivotal-export-format.md](docs/pivotal-export-format.md).
- **packages/web** — Hono SSR app on Cloudflare Workers, backed by D1.
  Full-text search (FTS5 trigram, Japanese-aware) plus ticket-number, date
  range, and user filters. Attachments are listed as metadata only.
- **db/schema.sql** — shared schema contract.

Authentication is handled in front of the app by Cloudflare Access;
the allowed-user list mirrors the Linear workspace members. The Access
application is managed in the Cloudflare dashboard, not in this repository.

## Deploying

The Worker and its D1 database run in the organization's Cloudflare account.
Deploy with a wrangler profile that is logged in to that account:

```bash
cd packages/web
npx wrangler auth create <profile>   # first time only
npm run deploy -- --profile <profile>
```

The Worker has no authentication of its own. The Access application covers only
the `workers.dev` hostname, so keep `preview_urls = false` and do not add a
route before Access covers it.

## Adding a project

1. Place the export under a local folder (CSV + per-story attachment dirs).
2. `packages/importer`: run the import with `--project <slug> --src <path>`.
3. Load the generated dump into D1 (`wrangler d1 execute pt-viewer --remote --file`).

## Permalinks

- Story: `/{project}/stories/{pivotal_id}`
- Comment: `/{project}/stories/{pivotal_id}#comment-{seq}`

The generated database and export data contain project-internal content and
must never be committed.
