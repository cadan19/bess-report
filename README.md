# bess-report

BESS.REPORT (bess.report) — static SEO ledger & /p/<market>/<slug>/ evidence dossiers for 100+ MW utility BESS.

## Autonomous Daily Rebuild
- **Build command:** `node build.mjs` (Node.js 22+, zero npm dependencies)
- **Output directory:** `dist/` (pre-rendered homepage, `/p/<market>/<slug>/` SEO dossiers with Schema.org `Dataset` JSON-LD, `sitemap.xml`, `llms.txt`, `llms-full.txt`, `openapi.json`, `feed.xml`)
- **Schedule:** Rebuilt automatically every morning at `07:10 UTC` via GitHub Actions (plus on-demand `workflow_dispatch` after the `07:00 UTC` FirmPower self-heal) and deployed to Cloudflare Pages project `bess-report-site`.
- **Offline Verifier & Daily Merkle Log:** https://github.com/cadan19/firmpower-verify