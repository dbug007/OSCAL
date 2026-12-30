# NIST OSCAL Catalog Explorer

A small, fast, **static** site that collects every NIST [OSCAL](https://pages.nist.gov/OSCAL/) control catalog, framework and baseline in one place and opens each one in an interactive **control explorer** - statements, assessment objectives, organization-defined parameters (ODPs), EXAMINE/INTERVIEW/TEST methods, related controls and references - all parsed live from the official OSCAL JSON.

A clean deep-indigo and teal interface (Source Sans Pro).

![catalogs](https://img.shields.io/badge/catalogs-15-25c8bf) ![controls](https://img.shields.io/badge/controls-4%2C500%2B-271c49) ![OSCAL](https://img.shields.io/badge/OSCAL-live%20parse-3b2b78)

> **Created by [Deepak](https://www.linkedin.com/in/deepakkpoddar/).** Provided for **research and educational purposes only**. Unofficial; not affiliated with, endorsed by, or an official product of NIST, CIS, CSA or FedRAMP.

## What's inside

| File | Purpose |
|---|---|
| [`index.html`](index.html) | Landing page - a filterable grid of every standard, grouped and searchable. |
| [`explorer.html`](explorer.html) | One generic OSCAL explorer engine. Open any catalog with `explorer.html?src=catalogs/<file>.json&name=<label>`. |
| [`catalogs/`](catalogs/) | 15 OSCAL catalog JSON files - the NIST public-domain set (from `usnistgov/oscal-content`) plus **CIS Controls v8** (converted from CIS's official OSCAL XML; see licensing note in [CATALOGS.md](CATALOGS.md)). |
| [`CATALOGS.md`](CATALOGS.md) | Official source links for every file + the NIST publication pages. |

## Catalogs included

- **SP 800-53** Rev 5 (with the full 800-53A assessment layer) and Rev 4
- **SP 800-53B baselines** - Rev 5 Low / Moderate / High / Privacy, Rev 4 Low / Moderate / High (resolved)
- **SP 800-171** Rev 3 (CUI) and **SP 800-172** (enhanced CUI)
- **SP 800-218** - Secure Software Development Framework (SSDF)
- **Cybersecurity Framework (CSF) 2.0**
- **AI Risk Management Framework (AI RMF) 1.0**
- **CIS Critical Security Controls v8** (Center for Internet Security - non-NIST; IG1/IG2/IG3, asset type and security function tagged)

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

Created by [Deepak](https://www.linkedin.com/in/deepakkpoddar/). This project is provided **for research and educational purposes only** and is not affiliated with, endorsed by, or an official product of NIST, CIS, CSA or FedRAMP.

Most control content is the **public-domain** OSCAL data published by NIST in
[`usnistgov/oscal-content`](https://github.com/usnistgov/oscal-content). This viewer is **unofficial**; where it and the
official NIST publications differ, the [NIST publications](https://csrc.nist.gov/) govern. The viewer code in this repo is
free to use and adapt.

**CIS Controls v8 is a third-party exception:** it is published by the Center for Internet Security (not NIST, not public
domain), derived here from CIS's own OSCAL release ([`CISecurity/CISControls_OSCAL`](https://github.com/CISecurity/CISControls_OSCAL))
under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) and the CIS Controls Terms of Use. Included here as a
non-commercial research/educational reference; CIS retains all copyright and trademarks. For any other use, obtain it directly from CIS.
