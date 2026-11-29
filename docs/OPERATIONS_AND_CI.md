# Operations, CLI, Testing & CI/CD Guide

This guide covers everything needed to run, test, automate, and consume **Portfolio Catalog Master** in production.

---

## 1. Command-Line Interface (`orchestrator.py`)

`orchestrator.py` is the single operational entry point for running pipelines locally or in CI.

```bash
# Run the complete pipeline across all 8 asset classes + regenerate schema docs
python orchestrator.py --all
# (Running `python orchestrator.py` with no flags also runs --all)

# Run a single asset module + regenerate schema docs
python orchestrator.py --module equities
python orchestrator.py --module mutual_funds
python orchestrator.py --module fixed_income
python orchestrator.py --module sgb
python orchestrator.py --module nps
python orchestrator.py --module commodities
python orchestrator.py --module crypto
python orchestrator.py --module ulips
python orchestrator.py --module insurance_products

# Regenerate docs/LIVE_CATALOG_REPORT.md only (no network calls)
python orchestrator.py --docs
```

### Module Runner Mapping
| `--module` Value | Runner Function | Target SQLite Database |
| :--- | :--- | :--- |
| `equities` | `run_equities()` | `data/master_equities_etfs.sqlite` |
| `mutual_funds` | `run_mutual_funds()` | `data/master_mutual_funds.sqlite` |
| `fixed_income` | `run_fixed_income()` | `data/master_fixed_income.sqlite` |
| `sgb` | `run_fixed_income()` | `data/master_fixed_income.sqlite` |
| `nps` | `run_nps()` | `data/master_nps.sqlite` |
| `commodities` | `run_commodities()` | `data/master_commodities.sqlite` |
| `crypto` | `run_crypto()` | `data/master_crypto.sqlite` |
| `ulips` | `run_ulips()` | `data/master_insurers_ulips.sqlite` |
| `insurance_products` | `run_insurance_products()` | `data/master_insurers_ulips.sqlite` |

---

## 2. Automated Test Suite (`tests/`)

The test suite uses `pytest` and runs completely offline using in-memory SQLite databases and mocked HTTP payloads.

```bash
# Run all tests
python -m pytest -v

# Or using the project virtual environment on Windows:
.\.venv\Scripts\python.exe -m pytest -v
```

### Test Files Overview
| Test File | Coverage |
| :--- | :--- |
| `tests/test_database.py` | SQLite WAL connections, atomic transaction commit/rollback, `_schema_documentation` registration |
| `tests/test_text_utils.py` | Devanagari stripping, `./` and `.\` prefix cleanup, trailing punctuation, corporate name normalization, UID generation |
| `tests/test_fixed_income.py` | NSI, US Treasury XML, RBI rate parsing, and schema checks |
| `tests/test_sgb.py` | SGB symbol regex parsing, maturity/coupon month calculation, batch upserts |
| `tests/test_nps.py` | NPS tier & asset class detection, NAV/return parsing |
| `tests/test_commodities_crypto.py` | IBJA bullion parsing, CoinGecko/CoinCap normalization & FX conversion |
| `tests/test_ulips.py` | SFIN inception date extraction, ULIP category/type classification, insurer matching |
| `tests/test_insurance_products.py` | UIN regex validation (10 & 11 chars), category rules, pagination, OpenXML `.xlsx` parsing, SQLite batch upsert |

---

## 3. GitHub Actions CI/CD Automation

The workflow at [`.github/workflows/daily_update.yml`](../.github/workflows/daily_update.yml) automates data refreshes and publishing:

```mermaid
flowchart LR
    TRIG["Triggers:<br/>1. Cron: '5 */2 * * *' (Every 2h)<br/>2. Push to main (ignoring docs/data)<br/>3. Manual workflow_dispatch"] --> SETUP["Checkout + Python 3.11 + pip install"]
    SETUP --> RUN["python orchestrator.py --all"]
    RUN --> COMMIT["git add -f data/*.sqlite docs/LIVE_CATALOG_REPORT.md<br/>Commit & Push to main if changed"]
    COMMIT --> RELEASE["Publish all 7 .sqlite files to<br/>GitHub Release (tag: latest)"]
```

### Key Workflow Details
- **Schedule**: `5 */2 * * *` (minute 5 of every 2nd UTC hour: 00:05, 02:05, 04:05, ..., 22:05 UTC).
- **Loop Prevention**: Pushes modifying only `README.md`, `.gitignore`, `data/**`, or `documentation/**` do not re-trigger the workflow (`paths-ignore`).
- **Permissions**: Requires `contents: write` to push bot commits (`github-actions[bot]`) and update the `latest` release via `softprops/action-gh-release@v2`.

---

## 4. Client / Mobile App Integration (e.g., Arthika)

Mobile and desktop client apps consume the 7 SQLite catalogs directly from GitHub without needing a custom backend server:

- **GitHub Release URLs (Recommended)**:
  ```text
  https://github.com/<OWNER>/portfolio-catalog/releases/download/latest/<filename>.sqlite
  ```
- **Raw `main` Branch URLs**:
  ```text
  https://raw.githubusercontent.com/<OWNER>/portfolio-catalog/main/data/<filename>.sqlite
  ```

### Synced Catalog Files
1. `master_equities_etfs.sqlite`
2. `master_mutual_funds.sqlite`
3. `master_fixed_income.sqlite` (contains both `master_fixed_income` and `master_sgb_tranches`)
4. `master_nps.sqlite`
5. `master_commodities.sqlite`
6. `master_crypto.sqlite`
7. `master_insurers_ulips.sqlite` (contains `master_insurers`, `master_ulip_funds`, `ulip_nav_history`, and `master_insurance_products`)

---

## 5. Troubleshooting

| Symptom | Likely Cause | Fix / Behavior |
| :--- | :--- | :--- |
| `NSE Bhavcopy` or `NSE SGB` returns `403` | Missing NSE session cookies | `bhavcopy.py` and `sgb_scraper.py` automatically warm up cookies via `GET https://www.nseindia.com` before querying archives/APIs. |
| `CoinGecko` rate-limited (`429`) | Public API quota | `http_client.py` retries 3 times with backoff; if still failing, `crypto_collector.py` falls back to `CoinCap`. |
| `IRDAI` HTML table missing | IRDAI switched to `.xlsx` links per insurer | `irdai_products_scraper.py` automatically detects `.xlsx` links and parses OpenXML sheets via `zipfile`; falls back to Life Council UIN directory if 0 products found. |
| Local `python` missing packages | Global Python used instead of `.venv` | Run commands using `.\.venv\Scripts\python.exe` (Windows) or activate `.venv`. |
