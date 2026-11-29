# Data Flow & Ingestion Pipelines

This document details the runtime execution flow of `orchestrator.py` and each individual domain pipeline.

---

## 1. Master Orchestrator Execution Flow

When `python orchestrator.py --all` (or `python orchestrator.py` with no arguments) runs, the pipeline executes 8 sequential stages:

```mermaid
flowchart TD
    START(["Start: python orchestrator.py --all"]) --> S1

    subgraph Pipeline["Fault-Isolated Pipeline Stages"]
        S1["1. Equities & ETFs<br/>NSE CSV + Bhavcopy + US SEC EDGAR<br/>→ master_equities_etfs.sqlite"]
        S2["2. Mutual Funds<br/>AMFI NAVAll.txt Stream<br/>→ master_mutual_funds.sqlite"]
        S3["3. Fixed Income & SGBs<br/>NSI + US Treasury + RBI + NSE SGB<br/>→ master_fixed_income.sqlite"]
        S4["4. National Pension System<br/>npsnav.in API<br/>→ master_nps.sqlite"]
        S5["5. Commodities<br/>IBJA HTML + Yahoo Spot<br/>→ master_commodities.sqlite"]
        S6["6. Crypto Assets<br/>CoinGecko (Fallback: CoinCap) + USD/INR<br/>→ master_crypto.sqlite"]
        S7["7. Insurers & ULIPs<br/>IRDAI Insurers + Life Council ASP.NET + Analytics<br/>→ master_insurers_ulips.sqlite"]
        S8["8. IRDAI Life Insurance Products<br/>IRDAI .xlsx / HTML (Fallback: Life Council)<br/>→ master_insurers_ulips.sqlite"]
    end

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8 --> DOCS
    DOCS["9. Regenerate Schema Docs<br/>generate_schema_docs.run()<br/>→ docs/LIVE_CATALOG_REPORT.md"]
    DOCS --> END(["Complete + Log Elapsed Time"])
```

> **Note on Error Handling**: Each stage (1–8) is wrapped in a `try/except Exception` block in `orchestrator.py`. If any stage raises an unhandled exception, the error is logged and execution proceeds to the next stage.

---

## 2. Detailed Module Data Flows

### 2.1 Equities & ETFs (`modules/equities/`)
1. **NSE Bhavcopy (`bhavcopy.py`)**:
   - Warms up cookies on `https://www.nseindia.com`.
   - Probes backwards up to 5 calendar days (skipping Saturdays and Sundays) to find the latest `sec_bhavdata_full_{DDMMYYYY}.csv`.
   - Builds an in-memory map: `SYMBOL -> CLOSE_PRICE` (falling back to `LAST_PRICE`).
2. **NSE Equities & ETFs (`nse_collector.py`)**:
   - Downloads `EQUITY_L.csv`, skips `SM` and `ST` series (`NSE_EXCLUDED_SERIES`), classifies `SGB*` as `SGB` and others as `STOCK`, generates `uid = "{CAT}_{SYMBOL}"`, and attaches Bhavcopy closing prices.
   - Downloads `eq_etfseclist.csv` (optional; logs warning on failure) and appends `ETF` records.
   - Upserts into `master_equities_etfs` on `uid` (preserving prior `latest_close` via `coalesce()` if Bhavcopy had no price).
3. **US SEC EDGAR (`sec_edgar_collector.py`)**:
   - Uses `SEC_HEADERS` (`PortfolioCatalogMaster/2.0`) to comply with SEC Fair Access Policy.
   - Fetches `company_tickers.json`, detects ETFs by keywords (`ETF`, `INDEX FUND`, `ISHARES`, `VANGUARD`, `SPDR`), formats symbol as `US:{TICKER}`, stores 10-digit zero-padded `CIK_{cik}` in `isin`, and upserts on `symbol`.

### 2.2 Mutual Funds (`modules/mutual_funds/amfi_collector.py`)
1. Streams `https://www.amfiindia.com/spages/NAVAll.txt` line by line (`stream=True`, 45s timeout).
2. Tracks stateful section headers:
   - Lines containing `"Mutual Fund"` update `current_amc`.
   - Other single-column non-header lines update `current_category`.
3. Semicolon-delimited (`;`) data rows with numeric `scheme_code` are parsed:
   - Supports both 8-column and 6-column AMFI formats.
   - Builds canonical `scheme_name` by joining base name, plan, and option without duplicating substrings.
   - Marks `ACTIVE` if `nav > 0`, otherwise `INACTIVE`.
4. Bulk upserts into `master_mutual_funds` on `scheme_code`.

### 2.3 Fixed Income & Sovereign Gold Bonds (`modules/fixed_income/`)

```mermaid
flowchart LR
    NSI["NSI Portal<br/>(Small Savings HTML)"] --> FI_COL["fixed_income_collector.py"]
    UST["US Treasury<br/>(Daily XML Atom Feed)"] --> FI_COL
    RBI["RBI Homepage<br/>(Policy Rates HTML)"] --> FI_COL
    FI_COL --> TBL1[("master_fixed_income")]

    NSE_SGB["NSE SGB API<br/>(sovereign-gold-bonds)"] --> SGB_SCR["sgb_scraper.py<br/>(Symbol Parser)"]
    SGB_SCR --> SGB_COL["sgb_collector.py"]
    SGB_COL --> TBL2[("master_sgb_tranches")]
```

- **NSI Scraper (`nsi_scraper.py`)**: Scrapes HTML tables from `nsiindia.gov.in`, matches rows against `NSI_SCHEME_PATTERNS` (PPF, SSY, SCSS, NSC, KVP, POMIS, POTD 1Y-5Y, PORD, POSA), and extracts the latest numeric interest rate.
- **US Treasury (`us_treasury_scraper.py`)**: Parses the Atom XML feed for the current year, reads the last `<entry>` (most recent day), and extracts 8 tenors (`1M` to `30Y`) via `TREASURY_SERIES`.
- **RBI Scraper (`rbi_scraper.py`)**: Parses RBI homepage tables for `RBI_REPO_RATE`, `RBI_BANK_RATE`, and `RBI_REVERSE_REPO`.
- **SGB Scraper (`sgb_scraper.py`)**:
  - Warms up NSE cookies, queries `/api/sovereign-gold-bonds`.
  - Parses symbols like `SGBFEB32IV` using regex `^SGB([A-Z]{1,3})([0-9]{2})([IVX]*)$` to dynamically derive `issue_date` (`maturity_year - 8`), `maturity_date` (end of maturity month), fiscal year name (`SGB 2023-24 Series IV`), statutory `2.50%` coupon rate, and semi-annual `coupon_months` (e.g., `2,8`).
  - Upserts in batches of 50 into `master_sgb_tranches`.

### 2.4 National Pension System (`modules/nps/nps_collector.py`)
1. Queries `https://npsnav.in/api/latest`.
2. Cleans scheme & PFM names, parses `NAV`, `Last Updated` (`YYYY-MM-DD`), and `1Y`/`3Y`/`5Y` returns.
3. Detects `tier` (`TIER_I`, `TIER_II`, `GOVERNMENT`, `CORPORATE`) and `asset_class` (`E`, `C`, `G`, `A`, `ALL`) using compiled regexes in `core/constants.py`.
4. Assigns tax sections `80CCD(1), 80CCD(1B), 80CCD(2)` for `TIER_I` schemes and upserts into `master_nps`.

### 2.5 Commodities (`modules/commodities/ibja_collector.py`)
1. Scrapes `https://ibjarates.com/` HTML tables, matching row labels against `BULLION_METADATA` (`GOLD 999`, `GOLD 995`, `GOLD 916`, `GOLD 750`, `GOLD 585`, `SILVER 999`, `PLATINUM 999`).
2. Prioritizes PM rate (`cells[2]`), falling back to AM rate (`cells[1]`).
3. Fetches global USD spot benchmarks for Gold (`GC=F`) and Silver (`SI=F`) from Yahoo Finance chart API.
4. Upserts into `master_commodities`, automatically updating `high_all_time = MAX(high_all_time, excluded.rate)` and `low_all_time = MIN(low_all_time, excluded.rate)`.

### 2.6 Crypto (`modules/crypto/crypto_collector.py`)
1. Fetches live `USDINR=X` exchange rate from Yahoo Finance.
2. Queries CoinGecko top 100 coins in INR (`vs_currency=inr`), computing `price_usd = price_inr / usd_inr_rate`.
3. If CoinGecko fails, automatically falls back to CoinCap (`api.coincap.io/v2/assets?limit=100`), computing `price_inr = price_usd * usd_inr_rate`.
4. Upserts into `master_crypto` on `symbol`.

### 2.7 Insurers & ULIPs (`modules/ulips/`)

```mermaid
flowchart TD
    IRDAI_ENT["irdai_entities.py<br/>IRDAI Life Insurers Table"] --> INS_TBL[("master_insurers")]
    LC["life_council.py<br/>ASP.NET ViewState Postbacks<br/>(Per Insurer + Calendar Days)"] --> RESOLVE["Insurer Resolution<br/>1. SFIN last 3 digits → reg_number<br/>2. Normalized corporate tokens"]
    INS_TBL --> RESOLVE
    RESOLVE --> CLASS["classify_ulip_fund()<br/>& extract_inception_date_from_sfin()"]
    CLASS --> ULIP_TBL[("master_ulip_funds")]
    CLASS --> HIST_TBL[("ulip_nav_history")]
    HIST_TBL --> ANALYTICS["analytics.py<br/>Compute ATH, ATL, Avg, 52W High/Low"]
    ANALYTICS --> ULIP_TBL
```

- `life_council.py` handles ASP.NET hidden `__VIEWSTATE` / `__EVENTVALIDATION` tokens, selects each insurer, opens the calendar widget, and iterates backwards through available dates until valid NAV rows are found.
- `ulip_collector.py` resolves each fund's insurer deterministically (first by matching the last 3 digits of the SFIN against `reg_number`, then by `clean_corporate_tokens()`), formats canonical names via `build_canonical_insurance_name()`, records daily NAVs in `ulip_nav_history`, and runs `update_ulip_price_analytics()`.

### 2.8 IRDAI Life Insurance Products (`modules/insurance/`)
1. `irdai_products_scraper.py` fetches `IRDAI_LIFE_PRODUCTS_URL` (with fallback to list/alt URLs).
2. If an HTML product table is found, it parses rows and follows pagination (`_find_next_page_url`, up to 200 pages).
3. If the page links to insurer `.xlsx` spreadsheets (`_find_xlsx_links`), it downloads each spreadsheet and parses `xl/sharedStrings.xml` + `xl/worksheets/sheet1.xml` using Python's built-in `zipfile` and `xml.etree.ElementTree`.
4. Validates UINs with regex `(?<!\d)(\d{3}[NL]\d{3,4}V\d{2})(?!\d)` and classifies categories (`ULIP`, `Group`, `Term Assurance`, `Annuity`, `Endowment`, `Whole Life`, `Health`, `Rider`, `Other`).
5. If IRDAI primary yields 0 products, falls back to Life Insurance Council (`LIFE_COUNCIL_UIN_URL`).
6. `insurance_collector.py` normalizes company/product names (`clean_company_name`, `build_canonical_insurance_name`) and upserts in batches of 100 into `master_insurance_products`.
