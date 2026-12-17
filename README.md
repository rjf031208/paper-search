<div align="center">

# 📄 Paper Search

**Search 310,000+ papers from 31 top robotics, control and aerospace venues — instantly, in your browser.**

[![Live site](https://img.shields.io/badge/Live-rjf031208.github.io%2Fpaper--search-4c9fda?style=for-the-badge)](https://rjf031208.github.io/paper-search/)
![Papers](https://img.shields.io/badge/papers-310,840-2ca02c?style=for-the-badge)
![Venues](https://img.shields.io/badge/venues-31-ff7f0e?style=for-the-badge)
![Backend](https://img.shields.io/badge/backend-none-9467bd?style=for-the-badge)

<a href="https://rjf031208.github.io/paper-search/explorer.html"><img src="docs/screenshot.png" alt="Paper Search explorer: keyword search for 'predictor' AND 'time delay'" width="900"></a>

</div>

---

## Why

Researchers in control and robotics read across many journals and conferences, but general search engines bury results in noise, and the publisher sites each search only their own titles. **Paper Search** puts every paper from a curated list of venues in one place and searches all of them at once, with no login, no server and no waiting.

## Features

- **Fast full-text search**: keyword search over titles and abstracts of 310k papers runs entirely in the browser. Up to three keywords combine with `AND` / `OR`.
- **Author search** that ignores accents, so `Lechappe` finds *Léchappé*.
- **Filters** by venue (grouped by field) and year range. Results sort by year, title or citation count.
- **Data analysis panel**: publications per year, venue breakdown, top keywords and most-cited papers for the current results.
- **Excel export** of any result set, abstracts included.
- **LaTeX in titles** rendered with KaTeX.
- **Fresh data**: new papers and citation counts are refreshed by a one-command pipeline.

## Coverage

| Field | Venues |
|---|---|
| 🤖 Robotics | T-RO · IJRR · Science Robotics · RA-L · JIRS · **ICRA** · **IROS** |
| 🎛️ Control Theory | T-AC · Automatica · T-CST · Control Eng. Practice · IEEE/CAA JAS · IJRNC · Nonlinear Dynamics · J. Franklin Inst. |
| ⚙️ Mechatronics | T-Mech · T-IE · T-II · Mechatronics · **AIM** |
| ✈️ Aerospace | T-AES · JGCD · J. Aircraft · Aerospace Sci. & Tech. |
| 🚁 UAV | Drones · Unmanned Systems |
| 🚗 Vehicle | T-ITS · T-VT · T-IV |
| 🧠 AI & Systems | Expert Systems with Applications · IEEE IoT-J |

Bold = conference. Coverage starts in 2000, or at a venue's first issue if later. About 220,000 papers include abstracts.

## How it works

```
OpenAlex ──► journals + abstracts ─┐
Crossref ──► conferences ──────────┼──► merge · de-duplicate · filter ──► data/*.json.gz ──► GitHub Pages
Crossref ──► citation counts ──────┘      (pipeline/, Python)              (static files)     (explorer.html)
```

**No backend.** The site is three static files on GitHub Pages. Making that fast for 310k papers took a few tricks:

- **Split, columnar data.** `core` (title, authors, year, citations: 17 MB gzipped) loads first and search works as soon as it arrives. DOIs and abstracts (43 MB) stream in afterwards.
- **Browser cache keyed by build ID.** Files are kept in Cache Storage. A repeat visit downloads only a tiny `meta.json` and is searchable in under a second.
- **Pre-normalised search text.** Accents and case are folded once at load time, so each keystroke is a plain substring scan.

**Data quality.** The pipeline checks each source against the others:

- Conference papers are matched by proceedings title *and* DOI stem, which keeps out look-alike conferences (ICRAE, ICRAS, …).
- Journal listings from OpenAlex are cross-checked against Crossref by DOI, and missing papers are backfilled.
- Front matter, errata, calls for papers and machine-translated records are filtered out.
- A deploy is refused if the paper count drops by more than 2%, if a source listing is truncated, or if any DOI appears twice.

## Run it yourself

View the site locally (opening the HTML file directly is blocked by the browser):

```bash
python -m http.server 8000      # or double-click serve.bat on Windows
# then open http://localhost:8000
```

Refresh the data and deploy:

```bash
pip install requests
cd pipeline
OPENALEX_API_KEY=... GH_TOKEN=... python update.py --push
```

See [REFRESH.md](REFRESH.md) for the full pipeline, options and pitfalls (in Korean).

## Repository layout

```
├── index.html          landing page
├── explorer.html       search, filters, analysis, Excel export
├── data/               generated data (meta.json + 3 gzipped files)
└── pipeline/           collection → merge → build → deploy
    ├── update.py               one-command refresh
    ├── venues_config.py        the venue list
    ├── step1_extra_openalex.py journals (OpenAlex)
    ├── step1c_crossref_conf.py conferences (Crossref)
    ├── step3_crossref_cites.py citations + backfill (Crossref)
    ├── step2c_conf_abstracts.py abstracts for Crossref records
    └── _make_papers_json.py    filter + build site data
```

## Credits

Metadata from [OpenAlex](https://openalex.org) (CC0) and [Crossref](https://www.crossref.org). Abstracts and titles belong to their publishers and authors.
Built by [@rjf031208](https://github.com/rjf031208), a graduate researcher in predictor-based control for time-delay systems and UAVs.
