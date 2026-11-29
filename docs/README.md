# Portfolio Catalog Master — Documentation Hub

Welcome to the complete production documentation for **Portfolio Catalog Master** (`portfolio-catalog`).

**Portfolio Catalog Master** is an automated, local-first financial data ingestion engine. It dynamically fetches, cleans, normalizes, and packages live market and regulatory data across **8 asset classes** into **7 portable SQLite databases** (`data/*.sqlite`). These databases are updated every 2 hours via GitHub Actions and published to GitHub Releases so mobile and desktop apps (such as **Arthika**) can download them for fast, offline-capable portfolio tracking.

---

## Documentation Index

| Document | Description |
| :--- | :--- |
| **[Architecture & Design](ARCHITECTURE.md)** | High-level system architecture diagram, layered codebase structure, core engineering principles, and module boundaries. |
| **[Data Flow & Pipelines](DATA_FLOW.md)** | End-to-end execution flow (`orchestrator.py`) and step-by-step flow diagrams for every asset scraper and collector. |
| **[Database Schema & ER Diagrams](DATABASE_SCHEMA.md)** | Complete Entity-Relationship (ER) diagrams, all 7 SQLite databases, table columns, indexes, and SQLite performance settings. |
| **[Configuration & Settings](CONFIGURATION.md)** | Every setting, file path, HTTP timeout/retry rule, official endpoint URL, enum, regex pattern, and text sanitizer explained. |
| **[Operations, CLI & CI/CD](OPERATIONS_AND_CI.md)** | How to run the app locally, CLI flags, unit testing (`pytest`), GitHub Actions 2-hour automation, and client app consumption. |
| **[Live Catalog Health Report](LIVE_CATALOG_REPORT.md)** | Auto-generated report with live row counts, active counts, timestamps, and sample JSON rows from the latest sync. |

---

## At a Glance: What This App Does

1. **Zero Hardcoding**: Every equity, mutual fund, NPS scheme, SGB tranche, bullion rate, crypto coin, ULIP fund, and IRDAI insurance policy is fetched dynamically at runtime from official exchange, government, or regulatory sources.
2. **Fault-Tolerant Orchestration**: `orchestrator.py` runs each domain pipeline inside an isolated `try/except` block—if one external API goes down, the remaining pipelines still succeed.
3. **Portable Single-Format Output**: Every dataset is stored in standardized SQLite (`.sqlite`) files with WAL mode, indexes, and an embedded `_schema_documentation` metadata table.
4. **English-Only Normalization**: All text fields strip Devanagari/Hindi characters, leading file-path/punctuation artifacts (`./`, `/`, `.\`), and normalize corporate names.
5. **Automated 2-Hour Sync**: `.github/workflows/daily_update.yml` runs every 2 hours, commits updated `.sqlite` files and schema docs to `main`, and publishes all 7 databases to the `latest` GitHub Release.

---

## Supported Asset Classes & Output Databases

| Asset Class | Primary Sources | Output SQLite File | Tables |
| :--- | :--- | :--- | :--- |
| **Indian & US Equities / ETFs** | NSE (`EQUITY_L.csv`, ETF list, Bhavcopy), US SEC EDGAR (`company_tickers.json`) | `data/master_equities_etfs.sqlite` | `master_equities_etfs` |
| **Indian Mutual Funds** | AMFI (`NAVAll.txt`) | `data/master_mutual_funds.sqlite` | `master_mutual_funds` |
| **Fixed Income & SGBs** | NSI (Ministry of Finance), RBI, US Treasury XML, NSE SGB API | `data/master_fixed_income.sqlite` | `master_fixed_income`, `master_sgb_tranches` |
| **National Pension System (NPS)** | NPS Trust / `npsnav.in` API | `data/master_nps.sqlite` | `master_nps` |
| **Precious Metals & Bullion** | IBJA (`ibjarates.com`), Global Spot Gold/Silver (`GC=F`, `SI=F`) | `data/master_commodities.sqlite` | `master_commodities` |
| **Crypto Assets** | CoinGecko (primary), CoinCap (fallback), Live USD/INR FX | `data/master_crypto.sqlite` | `master_crypto` |
| **Insurers, ULIPs & Life Policies** | IRDAI Life Insurers, IRDAI Life Products (`.xlsx`), Life Insurance Council | `data/master_insurers_ulips.sqlite` | `master_insurers`, `master_ulip_funds`, `ulip_nav_history`, `master_insurance_products` |

---

## Quick Start

```bash
# 1. Install dependencies
python -m pip install -r requirements.txt

# 2. Run the full master catalog pipeline
python orchestrator.py --all

# 3. Run a single module (e.g. sgb, equities, mutual_funds)
python orchestrator.py --module sgb

# 4. Run the automated unit test suite
python -m pytest -v
```
