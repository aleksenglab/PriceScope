**English** | [Українська](README.uk.md) | [Русский](README.ru.md)

# PriceScope — Universal Web Data Analyzer

A desktop application for collecting and analyzing products from online stores: prices, availability, SKUs, brands, models, photos and specifications — with ready-made Excel/CSV reports.

![Analysis tab](screenshots/en/01-analysis.png)

## Features

- **Site analysis** — collect products from a catalog and pagination pages from a single start URL (a category URL works too), with configurable page limit (up to 2000), depth and collected fields.
- **Check site** — quick one-page diagnostic without saving to history: how many products were found and how complete the fields are.
- **Batch analysis** — several sites in one run: independent mode per site, or comparative mode across stores (cheapest, pricier than the market, products available at only one store).
- **Store comparison** — a summary price matrix for store groups with manual match confirmation.
- **History** — compare two runs of the same site: new, disappeared and changed products and pages, plus a price dynamics chart.
- **Monitoring** — scheduled checks with notifications about price and availability changes; events are stored locally.
- **Reports** — Excel and CSV (UTF-8) with autofilters, in Russian, Ukrainian and English — the report language follows the interface language.

## How crawling works

The program works without hand-tuned settings for specific sites:

1. Plain HTTP crawling; on blocking (403/429) a browser is automatically engaged.
2. The browser first runs headless; if the site requires a bot check, a visible window opens and waits for manual solving (up to 120 seconds). CAPTCHAs are never solved automatically.
3. A universal filter drops junk sections (tags, blogs, cart, filters, foreign city sections), the queue learns URL shapes, and pagination (`page=2`, `?PAGEN_1=`, `page=all`, etc.) is prioritized.
4. Every collected page is written to the local database immediately — stopping or crashing does not lose already collected data.

Collected fields are chosen with checkboxes: price, old price, availability, SKU, brand, model, barcode, description, specifications, photos. Name, currency, link and category are always collected.

![Batch analysis](screenshots/en/02-batch.png)

## System requirements

- Windows 10/11 (64-bit);
- the exe runs without installation: the Chromium browser is already bundled;
- an internet connection is required in browser mode (sites open as in a regular browser);
- respecting robots.txt can be turned off with a checkbox if a site forbids the start in robots, but you are responsible for the legality of crawling.

Limitations: heavily bot-protected sites (DataDome/Akamai class) cannot be crawled reliably without proxies and unblock services.

## Demo

- [Example Excel report](demo/example_report.xlsx) — what a collected-products report looks like (the screenshots above were taken on the demo store books.toscrape.com).
- Screenshots of all tabs — in the [`screenshots/en/`](screenshots/en/) folder.

![Store comparison](screenshots/en/03-comparison.png)

![Monitoring](screenshots/en/04-monitoring.png)

![History](screenshots/en/05-history.png)

![About](screenshots/en/06-about.png)

## Download

**[⬇️ Download PriceScope.exe (Windows, 437 MB)](https://github.com/aleksenglab/PriceScope/releases/download/v1.0.0/PriceScope.exe)** — a single file, no installation required. All releases: https://github.com/aleksenglab/PriceScope/releases

## Keywords

web scraping, price monitoring, competitor price analysis, store comparison, product monitoring, online store parser, catalog scraping, Excel reports, automated price tracking, e-commerce analytics

## About and license

PriceScope is developed by **AleksEngLab**: https://github.com/aleksenglab

The source code is not published in this repository (see [LICENSE](LICENSE)). Third-party components (PySide6/Qt — LGPL-3.0, pypdf — BSD-3-Clause, Patchright/Playwright — Apache-2.0, etc.) are distributed under their own licenses, whose notices are retained in the distribution.
