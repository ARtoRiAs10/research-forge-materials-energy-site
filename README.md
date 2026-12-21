# research-forge-materials-energy-site

Public static website mirror for **research-forge-materials-energy** — part of the
[research-forge](https://github.com/ARtoRiAs10/research-forge-core) platform.

- **Live site:** https://artorias10.github.io/research-forge-materials-energy-site/
- **Private source code:** https://github.com/ARtoRiAs10/research-forge-materials-energy
- **Account:** ARtoRiAs10 (SSH host `github-ARtoRiAs10`)

## Automation
- `.github/workflows/pages.yml` deploys GitHub Pages on push.
- `.github/workflows/update.yml` runs **daily at 07:30 UTC** (or manually): fetches
  newly published papers, adds eligible prototypes for new papers, republishes
  the site, and commits prototypes/status to the private source repo.
Latest run status: `/api/v1/status.json`.

## License
GNU General Public License v3.0 — see [LICENSE](LICENSE).
