# NIST OSCAL Catalog Explorer

A small, fast, **static** site that collects every NIST [OSCAL](https://pages.nist.gov/OSCAL/) control catalog, framework and baseline in one place and opens each one in an interactive **control explorer** - statements, assessment objectives, organization-defined parameters (ODPs), EXAMINE/INTERVIEW/TEST methods, related controls and references - all parsed live from the official OSCAL JSON.

Styled after the **FedRAMP 20x** look (deep purple + orange/yellow, Source Sans Pro).

![catalogs](https://img.shields.io/badge/catalogs-14-C84525) ![controls](https://img.shields.io/badge/controls-4%2C100%2B-491C3D) ![OSCAL](https://img.shields.io/badge/OSCAL-live%20parse-782B65)

> **Created by [Deepak](https://www.linkedin.com/in/deepakkpoddar/).** Provided for **research and educational purposes only**. Unofficial; not affiliated with, endorsed by, or an official product of NIST or FedRAMP.

## What's inside

| File | Purpose |
|---|---|
| [`index.html`](index.html) | Landing page - a filterable grid of every standard, grouped and searchable. |
| [`explorer.html`](explorer.html) | One generic OSCAL explorer engine. Open any catalog with `explorer.html?src=catalogs/<file>.json&name=<label>`. |
| [`catalogs/`](catalogs/) | All 14 NIST OSCAL catalog JSON files (downloaded from `usnistgov/oscal-content`). |
| [`CATALOGS.md`](CATALOGS.md) | Official source links for every file + the NIST publication pages. |

## Catalogs included

- **SP 800-53** Rev 5 (with the full 800-53A assessment layer) and Rev 4
- **SP 800-53B baselines** - Rev 5 Low / Moderate / High / Privacy, Rev 4 Low / Moderate / High (resolved)
- **SP 800-171** Rev 3 (CUI) and **SP 800-172** (enhanced CUI)
- **SP 800-218** - Secure Software Development Framework (SSDF)
- **Cybersecurity Framework (CSF) 2.0**
- **AI Risk Management Framework (AI RMF) 1.0**

See [CATALOGS.md](CATALOGS.md) for every official link.

## Run it locally

The explorer `fetch()`es the JSON, so it needs to be served over HTTP (opening `explorer.html` directly from disk is blocked by the browser's `file://` security). Any static server works:

```bash
# from the repo root
npx serve .
#   or
python -m http.server 8080
```

Then visit `http://localhost:8080/`.

## Publish on GitHub Pages

```bash
git init && git add . && git commit -m "NIST OSCAL Catalog Explorer"
git branch -M main
git remote add origin https://github.com/<you>/<repo>.git
git push -u origin main
```

Then in the repo: **Settings → Pages → Build from branch → `main` / `/ (root)`**. Your site goes live at
`https://<you>.github.io/<repo>/` within a minute.

> The repo is ~45 MB (the OSCAL JSON is large), well within GitHub's limits. GitHub Pages serves the raw JSON from the same origin, so `fetch()` works with no extra configuration.

## Attribution & license

Created by [Deepak](https://www.linkedin.com/in/deepakkpoddar/). This project is provided **for research and educational purposes only** and is not affiliated with, endorsed by, or an official product of NIST or FedRAMP.

All control content is the **public-domain** OSCAL data published by NIST in
[`usnistgov/oscal-content`](https://github.com/usnistgov/oscal-content). This viewer is **unofficial**; where it and the
official NIST publications differ, the [NIST publications](https://csrc.nist.gov/) govern. The viewer code in this repo is
free to use and adapt.
