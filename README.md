# TimeNotch Open Static Central Registry

Official open-source static media timeline central registry for **[TimeNotch](https://github.com/InoriHimea/timenotch)** — zero-cost Git + GitHub Pages archive of sanitized Intro, Credits, Recap, and Preview segment packs.

- **Static Pages Endpoint**: `https://inorihimea.github.io/timenotch-registry`
- **Catalog Index**: `https://inorihimea.github.io/timenotch-registry/v1/catalog.json`
- **JSON Schema**: `schema/v1.season-pack.schema.json`

## Zero-Config Default in TimeNotch

TimeNotch connects to this public registry out of the box for read-only segment backfill before local analysis — **no UI configuration required**.

To point TimeNotch at your own forked or private registry (or enable push backups), override via container environment variables:

```yaml
environment:
  # Replace default repository (Pages URL is auto-derived unless overridden)
  TIMENOTCH_REGISTRY_REPO: "your-org/your-timenotch-registry"
  # Optional: custom Pages URL (GitHub Pages / Cloudflare Pages / self-hosted)
  # TIMENOTCH_REGISTRY_PAGES_URL: "https://your-org.github.io/your-timenotch-registry"
  # Optional: Fine-Grained PAT (Contents: Read & Write) to push sanitized packs
  # TIMENOTCH_REGISTRY_TOKEN: "github_pat_..."
  # Optional: enable periodic batch push (default: false)
  # TIMENOTCH_REGISTRY_AUTO_PUSH: "true"
  # Optional: disable central registry sync entirely (default: true)
  # TIMENOTCH_REGISTRY_ENABLED: "false"
```

## Repository Layout

```text
timenotch-registry/
├── schema/v1.season-pack.schema.json
├── data/series/{tmdb|bangumi|tvdb}/{bucket}/{id}/
│   ├── meta.json      # Sanitized cross-platform external IDs (zero local paths/secrets)
│   └── s01.json       # Episode -> duration_ms variants -> segments & provenance
├── scripts/build-static-pages.mjs
├── site/index.html
└── .github/workflows/publish-pages.yml
```

## License

- Build scripts & workflow templates: **GNU AGPL-3.0-or-later** (see [`LICENSE`](./LICENSE))
- Sanitized media segment timestamps under `data/`: public community timeline metadata (zero copyrighted media or local file paths).
