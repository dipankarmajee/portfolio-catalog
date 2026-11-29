# Configuration, Settings & Registry Reference

Every setting, path, HTTP policy, URL, enumeration, and normalization rule in **Portfolio Catalog Master** is centralized inside `core/`. No module hardcodes timeouts, file paths, or URLs.

---

## 1. File Paths & Network Settings (`core/config.py`)

### Directory & Database Paths
| Setting | Default Value | Description |
| :--- | :--- | :--- |
| `BASE_DIR` | Repository root (`Path(__file__).resolve().parent.parent`) | Project root directory |
| `DATA_DIR` | `BASE_DIR / "data"` | Output folder for all `.sqlite` files (auto-created) |
| `DOCS_DIR` | `BASE_DIR / "docs"` | Documentation folder (auto-created) |
| `DB_EQUITIES_ETFS` | `data/master_equities_etfs.sqlite` | Indian & US Equities / ETFs database |
| `DB_MUTUAL_FUNDS` | `data/master_mutual_funds.sqlite` | AMFI Mutual Funds database |
| `DB_FIXED_INCOME` | `data/master_fixed_income.sqlite` | Small Savings, Treasuries, RBI Rates & SGBs database |
| `DB_NPS` | `data/master_nps.sqlite` | NPS Schemes & NAVs database |
| `DB_COMMODITIES` | `data/master_commodities.sqlite` | IBJA Bullion & Global Spot database |
| `DB_CRYPTO` | `data/master_crypto.sqlite` | Top 100 Crypto Assets database |
| `DB_INSURERS_ULIPS` | `data/master_insurers_ulips.sqlite` | Insurers, ULIP Funds, NAV History & IRDAI Products |
| `OUTPUT_DOCS_PATH` | `docs/LIVE_CATALOG_REPORT.md` | Auto-generated schema health report |

### HTTP & Retry Settings (`core/config.py` & `core/http_client.py`)
| Setting | Value | Description |
| :--- | :--- | :--- |
| `DEFAULT_TIMEOUT` | `30` seconds | Default request timeout |
| `MAX_RETRIES` | `3` | Maximum automatic retries per HTTP call |
| `BACKOFF_FACTOR` | `1.0` | Exponential retry delay (`1s`, `2s`, `4s`) |
| `status_forcelist` | `[429, 500, 502, 503, 504]` | HTTP status codes that trigger automatic retry |
| `pool_connections` / `pool_maxsize` | `10` / `20` | `urllib3` HTTPAdapter connection pool limits |
| `DEFAULT_HEADERS` | Chrome 125 Windows `User-Agent`, `Accept`, `Accept-Language: en-US,en;q=0.9`, `Connection: keep-alive` | Browser-like headers for government/exchange portals |
| `SEC_HEADERS` | `User-Agent: PortfolioCatalogMaster/2.0 (contact@portfoliocatalog.local)` | Required by US SEC EDGAR Fair Access Policy |

---

## 2. Official Source URLs (`core/urls.py`)

| Constant | Target Endpoint |
| :--- | :--- |
| `NSE_HOME_URL` | `https://www.nseindia.com` |
| `NSE_EQUITIES_URL` | `https://archives.nseindia.com/content/equities/EQUITY_L.csv` |
| `NSE_ETF_URL` | `https://archives.nseindia.com/content/equities/eq_etfseclist.csv` |
| `NSE_BHAVCOPY_BASE_URL` | `https://archives.nseindia.com/products/content/sec_bhavdata_full_{date}.csv` |
| `NSE_SGB_API_URL` | `https://www.nseindia.com/api/sovereign-gold-bonds` |
| `BSE_SGB_API_URL` | `https://api.bseindia.com/BseIndiaAPI/api/SgbMaster/w` |
| `SEC_COMPANY_TICKERS_URL` | `https://www.sec.gov/files/company_tickers.json` |
| `AMFI_NAV_ALL_URL` | `https://www.amfiindia.com/spages/NAVAll.txt` |
| `NPS_LATEST_API_URL` | `https://npsnav.in/api/latest` |
| `IBJA_RATES_PORTAL_URL` | `https://ibjarates.com/` |
| `GLOBAL_SPOT_GOLD_URL` | `https://query1.finance.yahoo.com/v8/finance/chart/GC=F` |
| `GLOBAL_SPOT_SILVER_URL` | `https://query1.finance.yahoo.com/v8/finance/chart/SI=F` |
| `COINGECKO_TOP_URL` | `https://api.coingecko.com/api/v3/coins/markets?vs_currency=inr&order=market_cap_desc&per_page=100&page=1&sparkline=false&price_change_percentage=24h` |
| `COINCAP_ASSETS_URL` | `https://api.coincap.io/v2/assets?limit=100` |
| `USD_INR_EXCHANGE_RATE_URL` | `https://query1.finance.yahoo.com/v8/finance/chart/USDINR=X` |
| `IRDAI_LIFE_INSURERS_URL` | `https://irdai.gov.in/list-of-life-insurers1` |
| `IRDAI_LIFE_PRODUCTS_URL` | `https://irdai.gov.in/list-of-life-products?...delta=60...` |
| `IRDAI_LIFE_PRODUCTS_LIST_URL` | `https://irdai.gov.in/list-of-life-products` |
| `LIFE_COUNCIL_NAV_URL` | `https://www.lifeinscouncil.org/industry%20information/list_of_fund_NAVs.aspx` |
| `LIFE_COUNCIL_UIN_URL` | `https://www.lifeinscouncil.org/industry%20information/product_of_life_insurers.aspx` |
| `NSI_SCHEMES_RATES_URL` | `https://www.nsiindia.gov.in/InternalPage.aspx?Id_Pk=132` |
| `US_TREASURY_YIELD_CURVE_URL` | `https://home.treasury.gov/resource-center/data-chart-center/interest-rates/pages/xml?data=daily_treasury_yield_curve&field_tdr_date_value={year}` |
| `RBI_HOME_URL` | `https://www.rbi.org.in/` |

---

## 3. Domain Enumerations (`core/enums.py`)

- **`AssetClass`**: `STOCK`, `ETF`, `MUTUAL_FUND`, `FIXED_INCOME`, `NPS`, `COMMODITY`, `CRYPTO`, `ULIP`, `REIT_INVIT`, `SGB`, `INSURANCE_PRODUCT`
- **`Country`**: `IND`, `USA`, `GLOBAL`
- **`Currency`**: `INR`, `USD`
- **`Exchange`**: `NSE`, `BSE`, `NASDAQ`, `NYSE`, `AMEX`, `OTC`, `GLOBAL`
- **`InstrumentStatus`**: `ACTIVE`, `INACTIVE`, `SUSPENDED`, `MATURED`, `CLOSED`
- **`CompoundingFrequency`**: `ANNUAL`, `SEMI_ANNUAL`, `QUARTERLY`, `MONTHLY`, `DAILY`, `SIMPLE`, `N/A`
- **`PayoutFrequency`**: `AT_MATURITY`, `ANNUAL`, `SEMI_ANNUAL`, `QUARTERLY`, `MONTHLY`, `N/A`
- **`TaxTreatment`**: `EEE`, `EET`, `TAXABLE`, `SEC_80C`
- **`FixedIncomeCategory`**: `SMALL_SAVINGS`, `RETIREMENT`, `SOVEREIGN_GOLD_BOND`, `SOVEREIGN_BOND`, `BANK_DEPOSIT`, `TREASURY_BILL`, `GOVERNMENT_SECURITY`, `CORPORATE_BOND`, `POLICY_RATE`
- **`NpsTier`**: `TIER_I`, `TIER_II`, `ALL_CITIZEN`, `CORPORATE`, `GOVERNMENT`
- **`NpsAssetClass`**: `E`, `C`, `G`, `A`, `ALL`
- **`CommodityType` / `CommodityUnit` / `CommodityPurity`**: `GOLD`/`SILVER`/`PLATINUM`, `10_GRAMS`/`1_KG`/`TROY_OUNCE`, `999 (24K)`/`995 (24K)`/`916 (22K)`/`750 (18K)`/`585 (14K)`
- **`UlipCategory` / `UlipFundType`**: `EQUITY`/`DEBT`/`BALANCED`/`MONEY_MARKET`/`PENSION`/`DISCONTINUED`/`OTHER`, `INDIVIDUAL`/`GROUP`/`DISCONTINUED`

---

## 4. Text Normalization & Cleaning Rules (`core/text_utils.py`)

| Function | Purpose | Example |
| :--- | :--- | :--- |
| `clean_english_text(text)` | NFKD unicode normalize, strip Devanagari (`\u0900-\u097F`), strip leading `./`, `/`, `.\`, `-`, bullets, collapse whitespace | `"./ भारतीय / LIC Plan"` -> `"LIC Plan"` |
| `strip_punctuation_prefix(text)` | Removes leading `./`, `/`, `.\`, `\`, `-`, `•`, `*`, `|`, `~`, `>` | `". / Kotak Ace"` -> `"Kotak Ace"` |
| `strip_trailing_punctuation(text)` | Removes trailing `.`, `,`, `;`, `:`, `/`, `-` | `"Future Fund."` -> `"Future Fund"` |
| `clean_company_name(name)` | Standardizes corporate suffixes (`Company.` / `Co Ltd` -> `Co. Ltd.`, `Limited.` -> `Limited`) | `". / Kotak Mahindra Life Insurance Company."` -> `"Kotak Mahindra Life Insurance Co. Ltd."` |
| `extract_clean_brand(insurer)` | Extracts short display brand (maps `"Life Insurance Corporation..."` to `"LIC"`) | `"HDFC Life Insurance Co. Ltd."` -> `"HDFC Life"` |
| `build_canonical_insurance_name(insurer, product)` | Builds `"<Brand> - <Product>"` without duplicating brand if product already starts with it | `("Kotak Mahindra Life...", "Kotak Ace Investment")` -> `"Kotak Mahindra Life - Kotak Ace Investment"` |
| `canonicalize_identifier(prefix, id)` | Builds uppercase primary keys | `("STOCK", "TCS")` -> `"STOCK_TCS"` |
| `clean_corporate_tokens(name)` | Strips legal stopwords (`company`, `ltd`, `life`, `insurance`, etc.) for deterministic entity matching | `"HDFC Life Insurance Co. Ltd."` -> `"hdfc"` |

---

## 5. Module-Specific Constants (`core/constants.py` & Scrapers)

- **Equities**: `NSE_EXCLUDED_SERIES = ("SM", "ST")` excludes SME and Trade-to-Trade series from `EQUITY_L.csv`.
- **Fixed Income**: `NSI_SCHEME_PATTERNS` maps 12 statutory Indian small savings schemes (`PPF`, `SSY`, `SCSS`, `NSC`, `KVP`, `POMIS`, `POTD_1Y..5Y`, `PORD`, `POSA`) with statutory min/max tenures, deposit limits, compounding, and tax sections.
- **SGBs** (`modules/fixed_income/sgb_scraper.py`): `STATUTORY_COUPON_RATE = 2.50`, `MONTH_CODES` maps NSE symbol abbreviations (`JAN`, `FEB`, `MR`, `JU`, `OC`, `NV`, `DE`, `DC`, `D`, `J`, etc.) to calendar months, `coupon_day = 1`.
- **Insurance UINs** (`modules/insurance/irdai_products_scraper.py`): `_UIN_PATTERN = (?<!\d)(\d{3}[NL]\d{3,4}V\d{2})(?!\d)` matches both 10-char and 11-char IRDAI UINs; `_PAGE_DELAY_SECONDS = 1.5` polite crawl delay; `_CATEGORY_RULES` classifies `ULIP`, `Group`, `Term Assurance`, `Annuity`, `Endowment`, `Whole Life`, `Health`, `Rider`.
- **Exception Hierarchy** (`core/exceptions.py`): `CatalogError` -> `FetchError`, `ParsingError`, `DatabaseError`.

---

## 6. Python Dependencies (`requirements.txt`)

| Package | Minimum Version | Used For |
| :--- | :--- | :--- |
| `requests` | `2.31.0` | HTTP sessions & retries |
| `beautifulsoup4` | `4.12.0` | HTML parsing (NSI, RBI, IBJA, IRDAI, Life Council) |
| `pandas` | `2.0.0` | Tabular data utilities |
| `python-dateutil` | `2.8.2` | Flexible regulatory date parsing |
| `yfinance` | `0.2.35` | Market data ecosystem support |
| `lxml` | `5.0.0` | Fast HTML/XML parser backend |
| `curl_cffi` | `0.6.0` | TLS-fingerprint-compatible HTTP support |
| `pytest` | `8.0.0` | Automated unit test runner |
