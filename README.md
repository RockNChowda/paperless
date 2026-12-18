# paperless (image mirror)

Byte-identical copies of the official images the `paperless` app in RockNChowda/r2d2-apps runs on
VM 101. VM 101 only pulls from `ghcr.io/rocknchowda/*` (policy D-092), so they are copied here.
Nothing is built or changed.

| Tag | Copy of (same digest) |
|---|---|
| `app-3.6.2` | `ghcr.io/paperless-ngx/paperless-ngx:3.6.2` |
| `postgres-17` | `docker.io/library/postgres:17-bookworm` |
| `redis-7` | `docker.io/library/redis:7-alpine` |

Update: put the new upstream tag + digest in `.github/workflows/publish.yml`, run Actions ->
`publish`, then put the same digest in `apps/paperless/compose.yaml` in r2d2-apps by PR.
