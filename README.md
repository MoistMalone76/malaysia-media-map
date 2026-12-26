# Malaysia Media Map

**A single-file dashboard about who owns Malaysian news and how much you can trust it.**

[![Live site](https://img.shields.io/badge/live-moistmalone76.github.io%2Fmalaysia--media--map-0ea5e9)](https://moistmalone76.github.io/malaysia-media-map/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Single file](https://img.shields.io/badge/build-none-blue)](index.html)

Live site: **https://moistmalone76.github.io/malaysia-media-map/**

![Hero and Trust Model](screenshots/01-hero-trust-model.png)

## What it is

Malaysia Media Map puts 25 Malaysian news outlets on one page. For each one it shows:

- who owns it (18 owners and the outlets they control),
- a four-axis trust score you can re-weight yourself,
- the political leaning, with a note on the evidence behind it,
- the sources used for every call.

The trust score is a formula, not an opinion. It combines four signals that are scored independently, so a biased outlet can still score high on factuality.

## Trust model

`TrustScore = 35% · F + 20% · T + 15% · B + 30% · R`

| Axis | Weight | Meaning |
|---|---|---|
| F — Factuality | 35 | Sourcing, corrections, court-tested reporting |
| T — Ownership transparency | 20 | Disclosed vs opaque ownership |
| B — Balance | 15 | Low opinion and advocacy load |
| R — Track record | 30 | Independence under pressure |

Drag the four sliders and every score, chart and ranking on the page recalculates live. The default weights are `W = {F:35, T:20, B:15, R:30}`.

## Features

- **Trust Model** — the formula above, with sliders, a radar chart and a callout that explains why leaning and factuality are separate.
- **Versus Arena** — pick any two outlets and compare them head to head, with a delta and a note on what drives the gap.
- **Leaderboard** — 25 cards in a grid, sortable and searchable, with HIGH / MID / LOW tiers. Click a card to open its evidence dossier.
- **Ownership tree** — 18 owners and the 31 outlet cards they control, with lines drawn between an owner and their outlets. Click an owner to pin it.
- **Rank-Flip Explorer** — for close pairs, the smallest weight change that would flip the ranking.
- **Sensitivity Analysis** — 600 Monte-Carlo re-weightings (Dirichlet sampling) around your current slider settings, showing how stable each rank is.
- **Sources and methodology** — four cards of evidence: ownership records, court and regulatory records, media research, model inputs.
- **Jump nav** — sticky bar with six links (Model, Arena, Owners, Ranking, Flip, Sources). On phones it sits inside the top bar.
- **Back-to-top button** — appears after you scroll down.
- **Phone layout** — owners, outlets and sources fold to 6 / 6 / 1 items with "Show more" buttons, so the page is about 20 screens instead of 25. Jump chips are 32 px tall and the header is 98 px on phones.
- **Desktop layout** — between 641 px and 900 px the header compacts to 85 px so it stays on one row; above that it is 91 px.
- **Live top bar** — brand, green live dot, outlet and owner counts, and a local clock.

## Screenshots

| | |
|---|---|
| **Hero and Trust Model**<br>![Hero](screenshots/01-hero-trust-model.png) | **Versus Arena**<br>![Arena](screenshots/02-versus-arena.png) |
| **Ownership tree**<br>![Tree](screenshots/03-ownership-tree.png) | **Leaderboard**<br>![Leaderboard](screenshots/04-leaderboard.png) |
| **Rank-Flip Explorer**<br>![Flip](screenshots/05-rank-flip-explorer.png) | **Sensitivity Analysis**<br>![Sensitivity](screenshots/06-sensitivity-analysis.png) |
| **Sources and methodology**<br>![Sources](screenshots/07-sources-methodology.png) | |

## On a phone

On screens 640 px wide or less the page folds: 6 of 18 owners, 6 of 31 outlets and 1 of 4 source groups stay open, with **Show more** buttons for the rest. The jump chips move into the top bar.

| | |
|---|---|
| **Jump chips**<br>![Jump chips](screenshots/08-phone-jump-chips.png) | **Owners folded**<br>![Owners folded](screenshots/09-phone-owners-folded.png) |
| **Outlets folded**<br>![Outlets folded](screenshots/10-phone-outlets-folded.png) | **Sources folded**<br>![Sources folded](screenshots/11-phone-sources-folded.png) |

## Run it

Open `index.html` in any browser. No build step, no server, no dependencies.

A Malay-language version is available at `ms.html`.

For a local server (useful for phone testing):

```bash
python -m http.server 8765
```

Then open `http://127.0.0.1:8765/`.

## Project layout

```
malaysia-media-map/
  index.html          the whole dashboard (one file)
  screenshots/        PNG images of each section (2880 px wide)
  LICENSE             MIT
  README.md
```

## Data and notes

- 25 outlets, 18 owners.
- Scores are point-in-time estimates for discussion and learning. They are not a survey result.
- Every leaning call traces to documented evidence (Bursa filings, court records, MCMC actions, media research). See the Sources section in the page.
- Owner photos come from the IkatTepiNews app and are not changed here.
- On a phone, dragging the weight sliders changes the weights for that session. They are not saved; reloading resets them to the defaults.
- The page is about 13,748 px tall on a phone with the sections folded, and about 8,326 px on a 1440 px desktop.

## License

MIT. See [LICENSE](LICENSE). Copyright 2026 MoistMalone76.