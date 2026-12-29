# Bank Marketing Dashboard — campaign performance

A single-page dashboard of a Portuguese retail bank's phone marketing campaign (45,211 contacts), styled as a corporate BI report page.

## What it shows
- **KPI cards** — contacts, subscriptions, conversion rate, average call duration
- **Funnel** — contacts → reached 60s+ → previously contacted → subscribed, with the share of contacts converting
- **Conversion and reach rate by month** — clustered bars, pooled across the campaign months
- **What if** — a minimum-call-duration slider that recomputes the resulting conversion rate and contact count, with the rate curve plotted above it
- **Housing and loan matrix** — grouped rows with contacts, subscriptions, conversion rate (up/down marker against the overall rate) and average call, in-cell data bars
- **Conversion rate by job** — ranked bars

## Data
`raw/bank-full.csv` (not committed in this repository) — UCI Machine Learning Repository, *Bank Marketing* dataset (45,211 records, 16 columns).

Source: https://archive.ics.uci.edu/dataset/222/bank+marketing — licensed CC BY 4.0.

Caveats: the file carries no year column (the campaign ran May 2008 to November 2010), so months are pooled across the campaign rather than shown as a time series. Duration is in seconds and is measured after the call ends, so it is a description of the call, not a pre-call predictor. "Reached 60s+" is a display threshold, not a field in the data.

## Build

`index.html` is the published output: one self-contained page with its data, CSS and chart kit
inlined. The generator and the verification script that produced it are not in this repository, so
the page cannot be rebuilt or re-verified from here.

## Files
- `index.html` — the dashboard (open directly, no server needed)
