# Alchemical-3D Web Portal (`alchemical3d.net`)

Source repository for the public **[Alchemical-3D](https://alchemical3d.net)** documentation and project portal, built with **Material for MkDocs `9.x`** and deployed automatically to GitHub Pages via GitHub Actions.

- **Primary Canonical Domain:** `https://alchemical3d.net` (`docs/CNAME`)
- **Redirect Domains:** `alchemical3d.com` and `alchemical3d.org` (HTTPS `301` via Cloudflare DNS)
- **Contact:** [we@alchemical3d.net](mailto:we@alchemical3d.net) · [Alchemical-3D Discord](https://discord.gg/aE49DW2xXe)

---

## Local Development

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Strict build check (matches CI gate)
mkdocs build --strict

# Live local preview
mkdocs serve
```

---

## Deployment

Pushes to `main` automatically run `.github/workflows/ci.yml`, validating `mkdocs build --strict` and deploying the built artifact directly via `actions/deploy-pages` (no `gh-pages` branch required). Pull requests against `main` run the strict build check without deploying.

***
*Documentation prepared with AI editorial assistance • Engineered & maintained by Alchemical-3D.*
