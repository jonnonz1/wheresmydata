# wheresmydata — data

Open dataset describing where your data goes when you use a given software product. Compiled from company privacy policies + sub-processor lists.

**Mirror of `terms-data/` from the upstream monorepo.** Companies + vendors are versioned YAML; enrichment (parent company, metrics, risk digest, review cadence) is loader-written metadata.

## Layout

```
companies/<domain>.yaml     — per-company data-flow record
third-parties/<slug>.yaml   — vendor registry referenced by flows[].to
assets/logos/*.svg          — optimised vendor logos
seed/top-300.yaml           — curation list for the analyzer
index.json                  — compiled byCompany + byTracker lookup maps
```

## Schemas

- `companies/*.yaml` — see `company.schema.json` in the upstream monorepo
- `third-parties/*.yaml` — `third-party.schema.json`
- `seed/top-300.yaml` — `seed-top-300.schema.json`

## Consuming

This repo is read-only from the app side. The Chrome extension bundles `index.json`; the web app reads YAML via `@wheres/schema`. A CDN-friendly copy is available through jsDelivr:

```
https://cdn.jsdelivr.net/gh/jonnonz1/wheresmydata@main/index.json
https://cdn.jsdelivr.net/gh/jonnonz1/wheresmydata@main/companies/<domain>.yaml
```

## Status

Early seed — expect rapid churn. Companies with full enrichment blocks have been processed by the analyzer CLI; others are hand-authored placeholders.

| Count | What |
|---|---|
| 6 | companies |
| 29 | third-party vendors |
| 301 | seed targets queued for analysis |

## Contributions

Data corrections welcome — PRs against YAML files here. Changes to the schemas or tooling live upstream.
