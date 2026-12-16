# Console War Financials: Xbox vs PlayStation, from SEC filings

[![Monthly refresh](https://github.com/elijahvilla/console-war-financials/actions/workflows/refresh.yml/badge.svg)](https://github.com/elijahvilla/console-war-financials/actions/workflows/refresh.yml)

A pipeline that pulls Microsoft's 10-K and Sony's 20-F filings from SEC EDGAR and isolates each company's gaming segment. It puts both companies on the same currency and fiscal-year footing, checks the data, and produces a finance-style Excel variance report plus charts. GitHub Actions reruns it every month.

![Xbox vs PlayStation gaming revenue, FY2016-FY2026](docs/revenue_usd.png)

## Findings

The weak yen made PlayStation's growth look smaller. In FY2024 PlayStation revenue grew 17.1% in yen but only 9.8% in dollars. In FY2025 the gap was 9.4% vs 3.8%. Comparing it to Xbox in dollars without that context undersells how PlayStation actually did.

Activision closed most of the gap, but only for a while. Xbox's share of combined revenue went from 36.5% in FY2023 to 43.4% in FY2025, with a 39.0% jump in the year the deal closed. In FY2026 Xbox fell 7.1% while PlayStation still grew.

PlayStation became a digital business, and it shows in profit. Digital software went from 33% to 53% of outside sales between FY2017 and FY2026, while hardware fell from 55% to 30%. In FY2026 hardware dropped ¥191.6bn, yet operating income rose 11.7% and the margin recovered from 6.8% to 9.9%.

| What PlayStation sells | PlayStation operating margin |
|---|---|
| ![mix](docs/sony_mix.png) | ![margin](docs/sony_margin.png) |

## The Excel report

`reports/console_war_financials.xlsx` has five sheets: a head-to-head summary in USD; Xbox and PlayStation sheets with year-over-year variances, highlighting and an auto-written commentary line per year; a log of every number a later filing restated; and a sources sheet that traces each value back to its filing on EDGAR.

## How it works

The pipeline finds each company's annual filings, then parses the XBRL (the structured data version of the financial statements). Segment numbers only exist in its dimensional facts; the SEC's simpler API returns only company-wide totals. [`cwf/tag_map.yaml`](cwf/tag_map.yaml) maps the tags to metrics. It has to follow the labels as they change over time: Microsoft renamed its gaming member, and Sony switched from US GAAP to IFRS in FY2021.

Sony's yen are converted at each fiscal year's average USD/JPY rate from the Federal Reserve, and growth is shown in both currencies. Years are labeled by the year they end, so Sony's year ending March 2026 lines up with Microsoft's FY2026. The data is modeled in DuckDB ([`sql/`](sql)). When a later filing restates a year, the latest filing wins and the old value goes to the restatement log. Before anything gets reported, checks stop the run if Sony's product buckets don't sum to its revenue, if a year is missing, if a filing reports two values for the same number, or if a value has no USD conversion.

## Limits

Microsoft doesn't disclose gaming operating income or a hardware/content split, so margin and mix are PlayStation-only. The fiscal years are three months apart (June vs March), and the analysis is annual only. Sony's product split starts in FY2017. This is an analysis of reported results, not investment advice.

## Run it

```bash
pip install -r requirements.txt
cp .env.example .env          # set SEC_USER_AGENT="Your Name you@example.com"
python -m cwf.pipeline        # downloads and caches ~50 files
python -m cwf.pipeline --offline
python -m pytest -q           # 48 tests, all offline
```

Python, DuckDB, openpyxl, matplotlib, pytest, GitHub Actions. Data comes from SEC EDGAR and FRED, with no API keys.

Built with Claude Code from a written spec and plan. Those, plus the build log, are in [docs/ai-workflow/](docs/ai-workflow/).
