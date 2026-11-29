# Database Schema & Entity-Relationship Diagrams

All catalog data is stored in **7 portable SQLite databases** under `data/`. Every database is configured for high-read mobile/desktop performance and self-documents its own columns via an embedded `_schema_documentation` table.

> For **live row counts, file sizes, last-synced timestamps, and sample JSON records**, see the auto-generated report: [`docs/LIVE_CATALOG_REPORT.md`](LIVE_CATALOG_REPORT.md).

---

## 1. Entity-Relationship (ER) Diagram

```mermaid
erDiagram
    master_equities_etfs {
        TEXT uid PK "ASSET_CLASS_SYMBOL"
        TEXT symbol UK "Trading ticker"
        TEXT ticker_symbol "Normalized ticker"
        TEXT name "Clean English name"
        TEXT category "STOCK, ETF, SGB"
        TEXT country "IND, USA, GLOBAL"
        TEXT isin "ISIN or CIK_*"
        TEXT exchange "NSE, NASDAQ, NYSE"
        TEXT currency "INR, USD"
        REAL latest_close "Closing price"
        TEXT price_date "YYYY-MM-DD"
        TEXT status "ACTIVE, INACTIVE"
        TEXT updated_at "UTC ISO 8601"
    }

    master_mutual_funds {
        TEXT uid PK "MF_scheme_code"
        TEXT scheme_code UK "AMFI code"
        TEXT name "Searchable title"
        TEXT scheme_name "Full scheme name"
        TEXT isin_div_payout_or_growth "ISIN Growth/Payout"
        TEXT isin_div_reinvestment "ISIN Reinv"
        TEXT amc_name "AMC name"
        TEXT category "SEBI category"
        TEXT country "IND"
        TEXT currency "INR"
        REAL nav "Latest NAV"
        TEXT nav_date "YYYY-MM-DD"
        TEXT status "ACTIVE, INACTIVE"
        TEXT updated_at "UTC ISO 8601"
    }

    master_fixed_income {
        TEXT uid PK "FI_scheme_code"
        TEXT scheme_code UK "PPF, SSY, RBI_REPO_RATE..."
        TEXT name "Searchable title"
        TEXT scheme_name "Full title"
        TEXT issuer "Ministry / RBI / US Treasury"
        TEXT category "SMALL_SAVINGS, POLICY_RATE..."
        TEXT country "IND, USA"
        TEXT currency "INR, USD"
        REAL interest_rate_percent "Annual rate %"
        REAL senior_citizen_rate_percent "Senior rate %"
        TEXT compounding_frequency "ANNUAL, QUARTERLY..."
        TEXT payout_frequency "AT_MATURITY, ANNUAL..."
        INTEGER min_tenure_months "Min months"
        INTEGER max_tenure_months "Max months"
        REAL min_deposit "Min deposit"
        REAL max_deposit "Max deposit"
        TEXT tax_treatment "EEE, TAXABLE..."
        TEXT tax_section "80C, 10(11)..."
        TEXT effective_from "YYYY-MM-DD"
        TEXT formula_notes "Notes"
        TEXT status "ACTIVE"
        TEXT updated_at "UTC ISO 8601"
    }

    master_sgb_tranches {
        TEXT uid PK "SGB_symbol"
        TEXT symbol "e.g. SGBFEB32IV"
        TEXT name "e.g. SGB 2023-24 Series IV"
        TEXT series "e.g. Series IV"
        TEXT issue_date "YYYY-MM-DD"
        TEXT maturity_date "YYYY-MM-DD"
        REAL issue_price "Issue price INR/g"
        REAL coupon_rate "2.50"
        TEXT coupon_months "e.g. 2,8"
        INTEGER coupon_day "1"
        REAL latest_price "Traded LTP INR/g"
        TEXT price_date "YYYY-MM-DD"
        TEXT status "ACTIVE, REDEEMED"
        TEXT updated_at "UTC ISO 8601"
    }

    master_nps {
        TEXT uid PK "NPS_scheme_code"
        TEXT scheme_code UK "PFRDA code"
        TEXT name "Searchable title"
        TEXT scheme_name "Scheme title"
        TEXT pfm_name "Pension Fund Manager"
        TEXT tier "TIER_I, TIER_II..."
        TEXT asset_class "E, C, G, A, ALL"
        TEXT country "IND"
        TEXT currency "INR"
        REAL latest_nav "Latest NAV"
        TEXT nav_date "YYYY-MM-DD"
        REAL return_1y "1Y return %"
        REAL return_3y "3Y return %"
        REAL return_5y "5Y return %"
        TEXT tax_section "80CCD(1), 80CCD(1B), 80CCD(2)"
        TEXT status "ACTIVE, CLOSED"
        TEXT updated_at "UTC ISO 8601"
    }

    master_commodities {
        TEXT uid PK "COMMODITY_symbol"
        TEXT symbol UK "GOLD_999_10G, SILVER_999_1KG..."
        TEXT name "Clean title"
        TEXT commodity_type "GOLD, SILVER, PLATINUM"
        TEXT purity "999 (24K), 916 (22K)..."
        TEXT unit "10_GRAMS, 1_KG, TROY_OUNCE"
        TEXT country "IND, GLOBAL"
        TEXT currency "INR, USD"
        REAL rate "Current rate"
        TEXT rate_date "YYYY-MM-DD"
        REAL high_all_time "ATH rate"
        REAL low_all_time "ATL rate"
        TEXT source "IBJA, LBMA"
        TEXT status "ACTIVE"
        TEXT updated_at "UTC ISO 8601"
    }

    master_crypto {
        TEXT uid PK "CRYPTO_symbol"
        TEXT symbol UK "BTC, ETH..."
        TEXT name "Coin name"
        INTEGER market_cap_rank "Rank 1..100"
        REAL price_inr "INR price"
        REAL price_usd "USD price"
        REAL high_24h_inr "24h High INR"
        REAL low_24h_inr "24h Low INR"
        REAL price_change_24h_percent "24h %"
        REAL market_cap_inr "Market cap INR"
        REAL volume_24h_inr "24h Vol INR"
        TEXT price_date "YYYY-MM-DD"
        TEXT status "ACTIVE"
        TEXT updated_at "UTC ISO 8601"
    }

    master_insurers {
        TEXT insurer_id PK "INS_reg_number"
        TEXT name "Canonical company name"
        TEXT insurer_name "Official English name"
        TEXT reg_number "IRDAI Reg No"
        TEXT category "LIFE_INSURERS"
        TEXT website "Corporate URL"
        TEXT source_url "IRDAI URL"
        TEXT status "ACTIVE"
        TEXT updated_at "UTC ISO 8601"
    }

    master_ulip_funds {
        TEXT sfin PK "Statutory SFIN"
        TEXT name "Brand - Fund Name"
        TEXT fund_name "Clean fund name"
        TEXT insurer_id FK "References master_insurers"
        TEXT insurer_name "Insurer company name"
        TEXT category "EQUITY, DEBT, BALANCED..."
        TEXT fund_type "INDIVIDUAL, GROUP, DISCONTINUED"
        TEXT inception_date "YYYY-MM-DD"
        REAL latest_nav "Latest NAV"
        TEXT nav_date "YYYY-MM-DD"
        REAL nav_all_time_high "ATH NAV"
        REAL nav_all_time_low "ATL NAV"
        REAL nav_avg "Avg NAV"
        REAL nav_52w_high "52W High"
        REAL nav_52w_low "52W Low"
        TEXT status "ACTIVE, CLOSED"
        TEXT updated_at "UTC ISO 8601"
    }

    ulip_nav_history {
        TEXT sfin PK,FK "References master_ulip_funds"
        TEXT nav_date PK "YYYY-MM-DD"
        REAL nav "Historical NAV"
        TEXT recorded_at "UTC ISO 8601"
    }

    master_insurance_products {
        TEXT uin PK "IRDAI UIN e.g. 111N1333V03"
        TEXT product_name "Marketing name"
        TEXT name "Brand - Product Name"
        TEXT insurer_name "Registered insurer"
        TEXT category "ULIP, Endowment, Term..."
        TEXT status "ACTIVE, WITHDRAWN"
        TEXT launch_date "YYYY-MM-DD"
        TEXT updated_at "UTC ISO 8601"
    }

    master_insurers ||--o{ master_ulip_funds : "insurer_id"
    master_ulip_funds ||--o{ ulip_nav_history : "sfin"
```

---

## 2. Database Files & Index Reference

### 2.1 `data/master_equities_etfs.sqlite`
- **Table**: `master_equities_etfs`
- **Primary Key**: `uid` (`STOCK_{SYMBOL}`, `ETF_{SYMBOL}`, `US_STOCK_{TICKER}`, `US_ETF_{TICKER}`)
- **Unique Constraints**: `symbol`
- **Indexes**:
  - `idx_eq_symbol` on `(symbol)`
  - `idx_eq_isin` on `(isin)`
  - `idx_eq_cat` on `(category)`

### 2.2 `data/master_mutual_funds.sqlite`
- **Table**: `master_mutual_funds`
- **Primary Key**: `uid` (`MF_{scheme_code}`)
- **Unique Constraints**: `scheme_code`
- **Indexes**:
  - `idx_mf_code` on `(scheme_code)`
  - `idx_mf_name` on `(name)`
  - `idx_mf_status` on `(status)`
  - `idx_mf_category` on `(category)`

### 2.3 `data/master_fixed_income.sqlite`
Contains **two** domain tables:
1. **`master_fixed_income`**:
   - **Primary Key**: `uid` (`FI_{scheme_code}`)
   - **Unique Constraints**: `scheme_code`
   - **Indexes**: `idx_fi_code` on `(scheme_code)`, `idx_fi_cat` on `(category)`
2. **`master_sgb_tranches`**:
   - **Primary Key**: `uid` (`SGB_{symbol}`)
   - **Indexes**: `idx_sgb_symbol`, `idx_sgb_name`, `idx_sgb_series`, `idx_sgb_status`

### 2.4 `data/master_nps.sqlite`
- **Table**: `master_nps`
- **Primary Key**: `uid` (`NPS_{scheme_code}`)
- **Unique Constraints**: `scheme_code`
- **Indexes**: `idx_nps_code`, `idx_nps_name`, `idx_nps_pfm`, `idx_nps_tier`

### 2.5 `data/master_commodities.sqlite`
- **Table**: `master_commodities`
- **Primary Key**: `uid` (`COMMODITY_{symbol}`)
- **Unique Constraints**: `symbol`
- **Indexes**: `idx_comm_symbol`, `idx_comm_type`

### 2.6 `data/master_crypto.sqlite`
- **Table**: `master_crypto`
- **Primary Key**: `uid` (`CRYPTO_{symbol}`)
- **Unique Constraints**: `symbol`
- **Indexes**: `idx_crypto_sym`, `idx_crypto_rank`

### 2.7 `data/master_insurers_ulips.sqlite`
Contains **four** domain tables:
1. **`master_insurers`**:
   - **Primary Key**: `insurer_id` (`INS_{reg_number}`)
2. **`master_ulip_funds`**:
   - **Primary Key**: `sfin`
   - **Foreign Key**: `insurer_id` -> `master_insurers(insurer_id)`
   - **Indexes**: `idx_ulip_insurer`, `idx_ulip_cat`, `idx_ulip_name`
3. **`ulip_nav_history`**:
   - **Primary Key**: `(sfin, nav_date)`
   - **Foreign Key**: `sfin` -> `master_ulip_funds(sfin)`
4. **`master_insurance_products`**:
   - **Primary Key**: `uin`
   - **Indexes**: `idx_ins_prod_insurer`, `idx_ins_prod_category`, `idx_ins_prod_status`

### 2.8 `_schema_documentation` (Present in Every SQLite File)
Every database includes a `_schema_documentation` table populated by `register_schema_documentation()` in `core/database.py`:

| Column | Type | Description |
| :--- | :--- | :--- |
| `table_name` | `TEXT` (PK) | Name of the catalog table |
| `column_name` | `TEXT` (PK) | Column name |
| `data_type` | `TEXT` | SQLite type (`TEXT`, `REAL`, `INTEGER`) |
| `is_primary_key` | `INTEGER` | `1` if part of primary key, `0` otherwise |
| `description` | `TEXT` | Human-readable column description |

---

## 3. SQLite Engine Configuration (`core/database.py`)

Every connection opened via `get_connection(db_path)` applies:
- `timeout=30.0` seconds (prevents lock errors during concurrent reads).
- `conn.row_factory = sqlite3.Row` (dict-like column access).
- `PRAGMA journal_mode = WAL;` (Write-Ahead Logging for fast atomic writes and concurrent reads).
- `PRAGMA synchronous = NORMAL;` (Balanced durability and throughput).
- `PRAGMA foreign_keys = ON;` (Enforces referential integrity, e.g. `master_ulip_funds` -> `master_insurers`).
