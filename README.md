# Africa FX Board

A daily-updating exchange-rate board for 42 African currencies against the US dollar, euro and pound sterling. A scheduled GitHub Actions workflow collects the data; a single static page renders it. There is no server and no database.

`Python` `GitHub Actions` `JavaScript` `HTML` `CSS` `GitHub Pages`

**Live board:** https://leonce12.github.io/africa-fx-board/

![Africa FX Board](docs/screenshot.png)

---

## Problem

Exchange rates for many African currencies are scattered across bank sites and commercial dashboards, often behind sign-ups or mixed with unrelated markets. This project puts the continent's currencies on one readable page and keeps it current without anyone maintaining a server.

## Main features

- Current rate for each currency against USD, EUR and GBP.
- 24-hour percentage change and a 14-day sparkline per currency.
- A "movers" strip showing the currencies strengthening and weakening most against the dollar.
- Filter by country, currency name or code; sort A to Z, by biggest gainers or by biggest losers.
- Currencies shared by several countries (the CFA francs, for example) list every country that uses them.

## Technology stack

| Part | Technology |
|:--|:--|
| Data source | [open.er-api.com](https://www.exchangerate-api.com/docs/free), a free, keyless API queried once a day with base USD |
| Fetch and merge | Python 3.12 and `requests` (`scripts/fetch_forex.py`) |
| Automation | GitHub Actions on a daily cron, plus manual runs |
| Storage | `data/rates.json`, committed to the repository |
| Front end | One HTML file with inline CSS and JavaScript, no build step |
| Hosting | GitHub Pages |

## Architecture

```mermaid
flowchart LR
    C[GitHub Actions<br/>daily 06:00 UTC] --> S[fetch_forex.py]
    S -- GET base=USD --> API[open.er-api.com]
    S --> J[data/rates.json<br/>up to 120 days per currency]
    J -- commit and push --> R[(Repository)]
    R --> P[GitHub Pages]
    P --> B[index.html<br/>computes changes and sparklines in the browser]
```

Each run requests one USD snapshot and derives EUR and GBP rates arithmetically from that same snapshot, so all three reference currencies stay consistent with each other. Where an ISO code changed recently (Sierra Leone's redenomination, Zimbabwe's ZiG), the script tries the current code first and falls back to the older one. History is capped at 120 daily points per currency so the data file stays small.

## Installation and setup

```bash
git clone https://github.com/leonce12/africa-fx-board.git
cd africa-fx-board
pip install -r requirements.txt

python scripts/fetch_forex.py        # updates data/rates.json
python -m http.server 8000           # then open http://localhost:8000
```

The page loads `data/rates.json` with `fetch`, so it needs to be served over HTTP rather than opened as a file.

## Usage

To run your own copy, fork the repository, enable GitHub Pages (deploy from the default branch) and allow the workflow to write to the repository. The workflow then runs daily, or on demand from the **Actions** tab with **Run workflow**.

## Limitations and future improvements

- Rates are mid-market reference values from one free provider, updated once a day. They are not trading or bank rates and should not be used for transactions.
- The 24-hour change compares consecutive daily snapshots, so a missed run makes the next change cover two days.
- If the provider is unavailable, that day is skipped; there is no second source to fall back on.
- Possible additions: a second data provider for cross-checking, per-currency history pages and a CSV download.
