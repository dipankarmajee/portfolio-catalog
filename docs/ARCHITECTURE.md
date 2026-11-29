# System Architecture & Design

This document explains the overall architecture of **Portfolio Catalog Master**, how its layers interact, and the core engineering patterns that make it reliable in production.

---

## 1. High-Level System Architecture

```mermaid
flowchart TB
    subgraph Triggers["Triggers & Scheduling"]
        GHA["GitHub Actions Cron<br/>(Every 2 Hours: 5 */2 * * *)"]
        CLI["Manual CLI<br/>(python orchestrator.py)"]
    end

    subgraph Orchestration["Orchestration Layer"]
        ORCH["orchestrator.py<br/>(Fault-Isolated Runners)"]
        DOCGEN["generate_schema_docs.py<br/>(Health & Schema Reporter)"]
    end

    subgraph Modules["Domain Ingestion Modules (modules/)"]
        EQ["equities/<br/>nse_collector, sec_edgar_collector, bhavcopy"]
        MF["mutual_funds/<br/>amfi_collector"]
        FI["fixed_income/<br/>fixed_income_collector, nsi, rbi, us_treasury, sgb"]
        NPS["nps/<br/>nps_collector"]
        COMM["commodities/<br/>ibja_collector"]
        CRY["crypto/<br/>crypto_collector"]
        ULIP["ulips/<br/>ulip_collector, irdai_entities, life_council, analytics"]
        INS["insurance/<br/>insurance_collector, irdai_products_scraper"]
    end

    subgraph Core["Shared Core Framework (core/)"]
        CFG["config.py & urls.py"]
        HTTP["http_client.py<br/>(Retries, Pooling, Headers)"]
        TXT["text_utils.py<br/>(Sanitization, UIDs)"]
        DB["database.py & schemas.py<br/>(WAL, Atomic Txns, Docs)"]
        ENUM["enums.py & constants.py"]
    end

    subgraph Storage["Local Storage & Distribution"]
        SQLITE[("7 SQLite Databases<br/>data/*.sqlite")]
        MD["docs/LIVE_CATALOG_REPORT.md"]
        REL["GitHub Releases (tag: latest)<br/>& Git Main Branch"]
        APP["Client Apps<br/>(e.g., Arthika Android App)"]
    end

    GHA --> ORCH
    CLI --> ORCH
    ORCH --> EQ & MF & FI & NPS & COMM & CRY & ULIP & INS
    EQ & MF & FI & NPS & COMM & CRY & ULIP & INS --> HTTP & TXT & DB & ENUM
    HTTP & DB --> CFG
    DB --> SQLITE
    ORCH --> DOCGEN
    SQLITE --> DOCGEN
    DOCGEN --> MD
    SQLITE --> REL
    MD --> REL
    REL --> APP
```

---

## 2. Layered Codebase Structure

The repository is organized into four clean layers:

### Layer 1: Entry Points (Root)
- [`orchestrator.py`](../orchestrator.py): Unified CLI entry point (`--all`, `--module <name>`, `--docs`). Runs each asset domain sequentially inside isolated error handlers and triggers schema documentation generation at the end.
- [`generate_schema_docs.py`](../generate_schema_docs.py): Reads all 7 SQLite files, queries row counts, active counts, timestamps, sample rows, and `_schema_documentation`, and writes [`docs/LIVE_CATALOG_REPORT.md`](LIVE_CATALOG_REPORT.md).

### Layer 2: Core Framework (`core/`)
Shared infrastructure used by every module so no networking, SQLite, or text-cleaning logic is duplicated:
- [`core/config.py`](../core/config.py): Directory paths (`BASE_DIR`, `DATA_DIR`, `DOCS_DIR`), the 7 SQLite file paths, HTTP timeouts, retry defaults, and User-Agent headers.
- [`core/urls.py`](../core/urls.py): Single source of truth for all external government, exchange, and API URLs.
- [`core/http_client.py`](../core/http_client.py): `create_resilient_session()` and `HttpClient` with `urllib3.util.retry.Retry` exponential backoff and connection pooling.
- [`core/database.py`](../core/database.py): `get_connection()` (WAL mode, foreign keys, `sqlite3.Row`), `transaction()` atomic context manager, and `register_schema_documentation()`.
- [`core/schemas.py`](../core/schemas.py): Declarative column metadata tuples `(column_name, data_type, is_primary_key, description)` for all tables.
- [`core/text_utils.py`](../core/text_utils.py): Unicode NFKD normalization, Devanagari stripping, prefix/trailing punctuation cleanup, corporate name standardization, and canonical UID generation.
- [`core/enums.py`](../core/enums.py): `str`-backed `Enum` classes for asset classes, countries, currencies, exchanges, statuses, frequencies, tax treatments, and categories.
- [`core/constants.py`](../core/constants.py): Compiled regexes, NSI/RBI/Treasury mapping tables, IBJA bullion metadata, and ULIP classification keyword lists.
- [`core/exceptions.py`](../core/exceptions.py): Custom exception hierarchy (`CatalogError` -> `FetchError`, `ParsingError`, `DatabaseError`).

### Layer 3: Domain Ingestion Modules (`modules/`)
Each asset class lives in its own isolated package with dedicated scrapers and collectors:
- `modules/equities/`: NSE equities/ETFs, NSE Bhavcopy closing prices, and US SEC EDGAR tickers.
- `modules/mutual_funds/`: AMFI daily NAV stream parser.
- `modules/fixed_income/`: NSI small savings, RBI policy rates, US Treasury XML yield curves, and NSE Sovereign Gold Bond (SGB) tranches.
- `modules/nps/`: PFRDA NPS schemes, NAVs, and 1Y/3Y/5Y returns.
- `modules/commodities/`: IBJA Indian bullion rates (Gold/Silver/Platinum) and global LBMA/Yahoo spot prices.
- `modules/crypto/`: CoinGecko top 100 assets (with CoinCap fallback) and live USD/INR conversion.
- `modules/ulips/`: IRDAI registered life insurers, Life Insurance Council ASP.NET ULIP NAV scraper, and historical analytics.
- `modules/insurance/`: IRDAI life insurance product registry (`.xlsx` OpenXML parser + Life Council fallback) for traditional and linked policies.

### Layer 4: Data, Fallback, Docs & Tests
- `data/`: Output directory containing the 7 `.sqlite` master databases.
- `docs/`: Unified documentation folder containing architecture, flow, schema, config, operations guides, and the auto-generated `LIVE_CATALOG_REPORT.md`.
- `fallback/`: Legacy JSON fallback files (`fallbacks_equities.json`, `fallbacks_insurers_ulips.json`, `fallbacks_mutual_funds.json`) kept for reference; active pipelines fetch live data dynamically.
- `tests/`: Unit and integration test suite (`pytest`) covering database, text utils, and all asset scrapers/collectors.

---

## 3. Core Architectural Principles

| Principle | How It Is Implemented |
| :--- | :--- |
| **Fault Isolation** | `orchestrator.py` wraps each domain runner in its own `try/except`. A timeout in RBI or CoinGecko never aborts Equities, Mutual Funds, or Insurance. |
| **Idempotent Upserts** | Every table uses `INSERT INTO ... ON CONFLICT(...) DO UPDATE SET ...` with `coalesce()` guards so re-running every 2 hours safely updates prices without losing existing fields when an optional feed is unavailable. |
| **Single Storage Format** | All production outputs are strictly `.sqlite` files—no split JSON/CSV data files—making client-side mobile sync uniform. |
| **Self-Documenting Databases** | Every database contains a `_schema_documentation` table populated at runtime from `core/schemas.py`, allowing any consumer to inspect column meanings directly from SQLite. |
| **Zero External Excel Dependencies** | `irdai_products_scraper.py` parses `.xlsx` spreadsheets using Python's built-in `zipfile` and `xml.etree.ElementTree` (`xl/sharedStrings.xml` + `xl/worksheets/sheet1.xml`), avoiding `openpyxl` overhead. |
| **Automated Schema Evolution** | Collectors inspect `PRAGMA table_info(...)` on startup and run `ALTER TABLE` or table migrations automatically when new columns are introduced. |
