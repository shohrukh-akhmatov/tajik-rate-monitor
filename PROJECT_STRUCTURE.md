# Tajik Rate Monitor

**Repo:** `shohrukh-akhmatov/tajik-rate-monitor` · **Local folder:** `tajikratemonitor` · **Primary language:** Python · **Status:** active

> A headless-browser data pipeline that reads RUB→TJS rate tables from ten Tajik bank websites plus the National Bank of Tajikistan (NBT), converts them into deterministic T-Bank/Sberbank transfer rates with version-controlled coefficients, publishes JSON to GitHub Pages, and stages validated rows in Supabase for the Somoni iOS/Android apps. The local checkout folder (`D:\My Projects\tajikratemonitor`) does not match the GitHub repo name (`tajik-rate-monitor`); all URLs and code use the repo name, all local commands run from the folder.

## At a glance

| | |
|---|---|
| Type | Service (batch data collection + static JSON/dashboard on GitHub Pages) |
| Stack | Python 3.12, Playwright 1.55.0 (Chromium), requests 2.32.5, vanilla JS dashboard, Supabase REST + PL/pgSQL RPC, GitHub Actions |
| Min platform | Python 3.12 (CI pin, `.github/workflows/update-rates.yml:43`); both CI jobs run on `ubuntu-24.04` (`.github/workflows/update-rates.yml:35`, `:121`); local dev also works on Windows |
| Package / bundle id | n/a (not a distributable app). Supabase project ref `iufslbdtryxspuwsfbqn` (`.env.example:2`) |
| Build system | none — `pip` + `requirements.txt`; CI is a single workflow file |
| Entry point | `monitor.py:419` (`main`), then the script chain in `update-rates.yml:57-89` |
| Tests | `tests/` — `unittest` cases run under pytest, network stubbed by `tests/stub_deps.py:18` |
| CI | `.github/workflows/update-rates.yml` — jobs `collect` (line 34) and `deploy` (line 117), both on `ubuntu-24.04`; trigger is **`workflow_dispatch` only** |
| Docs here | `README.md`, `docs/rate_sync_optimization.md`, `supabase_schema.sql` (schema + publish RPC), this file |
| Size | 40 tracked files (+1 untracked), ~2.4k Python LOC in pipeline scripts, ~0.5k in `tests/`, 142 commits, last code commit `2026-11-24` (`7c94ec0`) |

## 1. What it does

**Collection**
- Visits Oriyonbank, Dushanbe City, Eskhata, Humo, ActivBank, Amonatbank, Spitamen, Vasl, Alif and IBT with a real headless Chromium (`monitor.py:300`), clicking rate-class tabs/selects so JavaScript-driven widgets render.
- Keeps rate classes separate — Transfers, Card, Cash, Non-cash, Retail, Legal entities, NBT (`CATEGORY_LABELS`, `monitor.py:105`) — and never silently substitutes one class for another.
- Collects NBT official USD/EUR/RUB/CNY/KZT reference rates from the NBT JSON API, then the NBT HTML page, then a 7-day cache (`reference_rates.py:225`, `MAX_STALE_DAYS` at line 23).
- Collects NBT commercial-bank **Credit Cards Buy/Sell** rows, which are the *only* source for USD/EUR bank card rates (`reference_rates.py:139`).
- Collects Alif's public `/api/rates` JSON (`reference_rates.py:315`, `alif_fallback.py:46`) — used as the explicit fallback base rate.
- Retains the last good rate when a site fails and marks it `stale` with `stale_from` (`monitor.py:382`), so a failed scrape can never be mistaken for a fresh observation.

**Calculation & validation**
- Applies per-bank coefficients from `config/rate_rules.json:11-38` to produce ready-to-use T-Bank and Sberbank rates (`calculate_rates.py:129`): `raw = base * coefficient`, published with 4 decimals.
- Resolves the base rate in a fixed order: own fresh transfer quote → Alif fallback → last valid calculated base (`choose_base`, `calculate_rates.py:51`).
- Flags anomalies before anything is publishable: `MISSING_BASE` (line 110), `BASE_JUMP` above `max_rub_base_change_pct` 5.0 (lines 116-127), `NBT_OUTLIER` outside the configured bounds (line 138).
- Sends a separate Telegram warning on anomalies and suppresses the normal change notification in that run (`telegram_warning.py:27`, gating in `update-rates.yml:94`).

**Output**
- Publishes `site/api/{rates,nbt,banks,calculated,index}.json` (schema v2) and the raw `site/results.json` / `site/calculated_rates.json` / `site/anomalies.json` / `site/history.json` on GitHub Pages (`https://shohrukh-akhmatov.github.io/tajik-rate-monitor/`).
- Stages every run in `rate_calculation_runs` + `rate_calculation_staging`, then calls the `publish_rate_calculation_run(uuid)` RPC only when `anomaly_count == 0` (`sync_supabase.py:150`, `supabase_schema.sql:215`).
- Sends a Telegram change digest (RUB Cash/Transfer per 1,000 RUB, USD/EUR card buy) and a dedicated "switched to/from fallback" line (`telegram_notify.py:60`, `:213`).

No accounts, no monetization, no offline mode. The dashboard is English; scraped UI strings are Russian and mapped to English labels.

## 2. Repository layout

```
.
├── monitor.py                 browser collector for the 10 banks; writes site/results.json + history.json
├── postprocess.py             second pass: Amonat, Alif API, USD/EUR card-buy, category remap
├── reference_rates.py         NBT official + NBT commercial-bank table + Alif /api/rates
├── alif_fallback.py           small Alif /api/rates scanner; rewrites reference_rates.alif_api
├── rub_reference.py           RUB-only scan: reuses last NBT snapshot, fills missing transfer rate
├── calculate_rates.py         coefficients + anomaly checks -> calculated_rates.json / anomalies.json
├── publish_api.py             builds site/api/*.json (schema v2 envelopes)
├── sync_supabase.py           POST staging rows, then publish RPC
├── telegram_warning.py        anomaly-only Telegram warning
├── telegram_notify.py         rate-change digest + fallback-switch lines
├── generate_pages.py          legacy static HTML generator — NOT called by CI (see §8)
├── supabase_schema.sql        idempotent Supabase schema, RLS and publish RPC (516 lines)
├── config/
│   ├── banks.json             canonical IDs + aliases (not read by any script — see §8)
│   └── rate_rules.json        coefficients, fallback policy, anomaly bounds, rounding
├── docs/rate_sync_optimization.md   notes on the publish RPC value-change detection
├── site/                      GitHub Pages root; generated, but committed snapshots exist
│   ├── index.html             dashboard shell
│   ├── app.js                 dashboard logic (15 minified-ish lines)
│   ├── styles.css             dashboard styling
│   ├── api/                   rates.json, nbt.json, banks.json, calculated.json, index.json
│   ├── results.json           latest bank observations (schema_version 1)
│   ├── calculated_rates.json  latest calculated rows + anomalies
│   └── nbt_last_valid.json    NBT snapshot cache used when nbt.tj is down
├── tests/                     unittest suites + stub_deps.py (blocks all network)
├── test_supabase_key.py       untracked one-off connection probe (see §9)
├── .github/workflows/update-rates.yml   the only workflow: collect -> deploy
└── requirements.txt           playwright==1.55.0, requests==2.32.5, pytest==8.3.3
```

**What lives where:** `monitor.py` owns bank-site scraping and the retained-last-good policy; `postprocess.py` owns every bank whose rate is *not* in the plain Transfer table (Amonat Remittances, Alif API, USD/EUR card buy) and rewrites categories; `reference_rates.py` owns NBT and the Alif fallback API; `calculate_rates.py` owns all arithmetic and validation; `publish_api.py` owns the public API contract; `sync_supabase.py` owns everything database; `site/` is deployment output.

## 3. Architecture

**Layers (in pipeline order).** Each stage is a standalone script reading/writing `site/*.json`; there is no shared library, no package, no classes beyond `BankConfig` (`monitor.py:28`).

1. Collectors — `monitor.py`, `postprocess.py`, `reference_rates.py`, `alif_fallback.py`, `rub_reference.py`.
2. Normalizer — `normalize_existing` (`postprocess.py:365`) maps `retail`→`cash` for Eskhata/ActivBank and Vasl `generic`→`cash`; `apply_card_buy` (`postprocess.py:400`) adds `card_buy` blocks without changing the existing app contract.
3. Calculator — `calculate_rates.py:93`; reads `config/rate_rules.json:9`, previous deployed `results.json`/`calculated_rates.json` (via `fetch_json`, line 14) to compute change percentages and last-valid bases.
4. Validator/notifier — anomalies list → `telegram_warning.py`.
5. Publishers — `publish_api.py` (static JSON) and `sync_supabase.py` (staging + RPC).
6. Consumers — GitHub Pages dashboard (`site/app.js`) and the Supabase tables read by the mobile apps.

**State & concurrency.** All state is the committed/hosted JSON files; the "database" for local runs is `site/`. Scripts are sequential; Playwright work is `asyncio` with one browser, one context per bank (`collect_bank`, `monitor.py:300`), and a new context per card-buy scrape (`postprocess.py:327`). No DI, no framework, no retries beyond hand-written loops (`get_public_json` `monitor.py:357`, `fetch_json` `calculate_rates.py:14`, `request_with_retry` `sync_supabase.py:42`).

**Main data flow**

```mermaid
flowchart TD
    A["monitor.py — Playwright Chromium over 10 bank sites"] --> B["postprocess.py — Amonat, Alif API, USD/EUR card buy, category remap"]
    C["reference_rates.py — NBT API then HTML then 7-day cache"] --> B
    D["alif_fallback.py — alif.tj/api/rates"] --> B
    E["rub_reference.py — RUB-only runs"] --> B
    B --> F["site/results.json"]
    F --> G["calculate_rates.py — base policy, coefficients, anomalies"]
    G --> H["site/calculated_rates.json + site/anomalies.json"]
    H --> I["telegram_warning.py — only when anomalies"]
    H --> J["publish_api.py — site/api/*.json"]
    H --> K["sync_supabase.py — staging rows + publish RPC"]
    J --> L["GitHub Pages dashboard at /tajik-rate-monitor/"]
    K --> M["Supabase: exchange_rates, national_bank_rates, app_configuration.tajikistan_card_rates"]
    M --> N["Somoni iOS and Android apps"]
    F --> O["telegram_notify.py — change digest"]
    H --> O
```

**Base-rate decision** (`calculate_rates.py:32-68`): a bank may use its own quote only if it is not in `base_rate_policy.fallback_for` (`config/rate_rules.json:5` — currently `ibt, spitamen, vasl, alif, humo`), its `transfer` record is not `stale`/`fallback_source`, and buy < sell. Anything else uses Alif, then the last valid calculated base.

**External services and where they are wired**

| Service | Endpoint / table | Where |
|---|---|---|
| Bank websites | see `BANKS`, `monitor.py:41-103` | `monitor.py:314` (`page.goto`) |
| NBT JSON API | `https://nbt.tj/en/kurs/rate_export.php` | `reference_rates.py:18`, parsed at `:54` |
| NBT HTML (fallback) | `https://nbt.tj/en/kurs/kurs.php` | `reference_rates.py:19`, parsed at `:76` |
| NBT commercial cards | `https://nbt.tj/en/kurs/kurs_kommer_bank.php` | `reference_rates.py:20`, parsed at `:139` |
| Alif rates API | `https://alif.tj/api/rates` | `reference_rates.py:21`, `alif_fallback.py:7`, `postprocess.py:17` |
| Telegram Bot API | `sendMessage` | `telegram_notify.py:190`, `telegram_warning.py:19` |
| Supabase REST | `{SUPABASE_URL}/rest/v1/{table}` and `/rpc/{fn}` | `sync_supabase.py:60`, `:72` |
| Supabase Edge Function | `.../functions/v1/rescan-rates` (called by the dashboard button) | `site/app.js:14` |
| GitHub Pages | `https://shohrukh-akhmatov.github.io/tajik-rate-monitor/` | `monitor.py:20`, `update-rates.yml:113` |

## 4. Dependencies

**Runtime / dev (`requirements.txt`, 3 lines, all exact-pinned)**

| Name | Version | Purpose | Notes |
|---|---|---|---|
| playwright | 1.55.0 | headless Chromium automation | needs `python -m playwright install chromium` before first run |
| requests | 2.32.5 | NBT/Alif HTTP, Supabase REST, Telegram | used by every non-browser module |
| pytest | 8.3.3 | test runner for the `unittest` suites | dev-only; CI never runs it |

No `pyproject.toml`, `setup.py`, `setup.cfg`, lockfile or linter config exists in the repo; the tests are also runnable with `python -m unittest discover tests`.

**Infrastructure / services**

| Name | Version / plan | Purpose | Notes |
|---|---|---|---|
| GitHub Actions | `actions/checkout@v6`, `setup-python@v6`, `cache/restore@v5`, `cache/save@v5`, `upload-artifact@v5`, `upload-pages-artifact@v5`, `configure-pages@v6`, `deploy-pages@v5` | CI + Pages deploy | pinned by tag, `update-rates.yml:39-128`; both jobs pinned to `ubuntu-24.04` (`:35`, `:121`) because Playwright's `--with-deps` install failed on the floating image (commit `af29ad6`); `deploy-pages` was reverted to v5 because v6 does not exist (commit `bca6449`) |
| Python in CI | 3.12 | runtime | `update-rates.yml:43` |
| Supabase | project `iufslbdtryxspuwsfbqn` | production tables for the apps | service-role key used only in Actions, never in the frontend (`README.md:61`) |
| Telegram Bot API | bot token + chat id | alerting | optional; scripts print a skip message when unset |
| NBT + 10 bank sites | public pages/APIs | scrape targets | no API keys |

Nothing is vendored, patched or forked. The one heavy dependency is Playwright's Chromium download (~150 MB); CI installs it with `--with-deps`.

## 5. Data model & storage

All persistence is **JSON files in `site/`** plus **Supabase tables**; there is no local SQLite/Room store and no database driver (raw REST via `requests`).

**`site/results.json`** — schema_version 1, `generated_at`, `timezone` (`Asia/Dushanbe`), `unit` ("TJS per 1 RUB; `*_per_1000` = TJS per 1,000 RUB"), `disclaimer`, `banks[]`.
Bank object: `id`, `name`, `source`, `suitability` (`direct_candidate` | `verify_app` | `experimental` | `wrong_rate_class` | `unsupported`), `note`, `primary_category`, `rates{}`, `status` (`ok` | `partial` | `no_rate` | `stale` | `error`), `error`, `source_updated_at`, `fetched_at`, `last_success_at`, optional `card_buy{}`, `card_buy_source`, `card_buy_status`.
Rate record: `label`, `buy`, `sell`, `buy_per_1000`, `sell_per_1000`, `selector_found`, `raw`, plus `stale` / `stale_from` / `fallback_source` when not fresh (`monitor.py:288`, `:391`, `rub_reference.py:108`).

**`site/calculated_rates.json`** — `generated_at`, `rules_version` (2), `anomaly_count`, `anomalies[]`, `nbt_status`, `nbt_stale`, `nbt_stale_age_days`, `alif_fallback_rub`, `alif_fallback_source`, `rates[]`.
Row: `service_slug` (`t-bank` | `sberbank` | `bank-card` | `nbt-reference`), `bank_code`, `bank_name`, `currency_code`, `base_rate`, `base_source_bank_code`, `base_source_kind` (`bank_transfer_observation` | `alif_api` | `alif_transfer_observation` | `official_nbt` | `nbt_commercial_bank_card_buy` | `last_valid_route`), `coefficient`, `raw_calculated_rate`, `final_rate`, `sample_source_amount`, `sample_target_amount`, `status` (`ok` | `stale` | `anomaly`), `anomaly_code`, `anomaly_message`, `source_observed_at`. The committed snapshot has 53 rows: 10 T-Bank + 10 Sberbank + 5 NBT + 28 bank-card.

**Other artifacts** — `site/anomalies.json` (`generated_at`, `anomalies[]`); `site/history.json` (append-only change log, capped at 5000 entries by `monitor.py:416`); `site/nbt_last_valid.json` (NBT cache with `cached_at`, rejected after 7 days, `reference_rates.py:204`); `site/api/*.json` (schema_version 2 envelope: `generated_at`, `source`, `status` = `ok` | `needs_review`, `rates[]`, plus `endpoints[]` in `index.json`).

**Supabase** — created by `supabase_schema.sql` (idempotent, run once in the SQL editor):

| Table | Key columns | Purpose |
|---|---|---|
| `transfer_services` | `slug` unique, `is_active`, `revision` | seeded with `sberbank` and `t-bank` (`:53-61`) |
| `rate_calculation_runs` | `id`, `status`, `anomaly_count`, `source_commit` | one audit row per pipeline run |
| `rate_calculation_staging` | `run_id` FK, `service_slug`, `bank_code`, `currency_code`, `base_rate`, `coefficient`, `final_rate`, `status`, `is_manual_override` | audit copy of every calculated row (`:78-101`) |
| `exchange_rates` | `service_id`, `destination_bank_name`, `effective_rate`, `verification_status`, `is_current`, `revision` | production RUB→TJS rows read by the apps |
| `national_bank_rates` | `currency_code` unique, `buy_rate`, `sell_rate`, `revision` | NBT reference rates |
| `app_configuration` | `key`, `value` jsonb | `tajikistan_card_rates` array of `{bank_name, currency_code, tjs_per_unit, updated_at, source}` |
| `rate_monitor_rescan_state` | singleton `id = true`, `last_triggered_at` | 300 s rescan cooldown (`claim_rate_monitor_rescan`, `:159`) |

Global revision sequence: `moneytj_revision_seq` (`:7`), exposed to clients via `moneytj_current_revision()` (`:19`). Migrations are the idempotent SQL script only; there is no migration framework. RLS is enabled on all six tables with public-read policies (`:489-516`).

## 6. Build, run, test

**Prerequisites.** Python 3.12+ (CI pins 3.12; on this Windows machine `py --version` reports 3.13.17 and `python` resolves to a Microsoft Store stub, so use `py`). Network access to the bank sites, nbt.tj, alif.tj, Supabase and Telegram.

**First-time setup (PowerShell, from the project root)**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m playwright install chromium
Copy-Item .env.example .env   # then fill in real values
```

**Environment variables** (`.env` is loaded by `sync_supabase.py:12`; CI passes them as repo secrets in `update-rates.yml:79-87`, plus `TELEGRAM_TEST` at `:99`)

| Variable | Needed by | Meaning |
|---|---|---|
| `SUPABASE_URL` | `sync_supabase.py:27` | project URL, e.g. `https://iufslbdtryxspuwsfbqn.supabase.co` |
| `SUPABASE_SERVICE_ROLE_KEY` | `sync_supabase.py:28` | service-role key; Actions only, never shipped to the frontend |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | `telegram_notify.py:184`, `telegram_warning.py:14` | optional alerting |
| `RATE_SCAN_MODE` | `sync_supabase.py:29` | `daily` (default) or `rub`; recorded in the run notes |
| `TELEGRAM_TEST` | `telegram_notify.py:242` | `1`/`true` sends a full snapshot instead of a diff |
| `GITHUB_SHA` | `sync_supabase.py:173` | written to `rate_calculation_runs.source_commit` |

**Run the pipeline in CI order**

```powershell
python monitor.py            # all 10 banks -> site/results.json, site/history.json
python reference_rates.py    # daily scan only
python alif_fallback.py      # every scan
python rub_reference.py      # instead of reference_rates.py on RUB-only scans
python postprocess.py        # Amonat/Alif/card-buy + category remap
python calculate_rates.py    # -> site/calculated_rates.json, site/anomalies.json
python telegram_warning.py   # no-op without anomalies
python publish_api.py        # -> site/api/*.json
python sync_supabase.py      # staging rows + publish RPC (needs credentials)
python telegram_notify.py    # change digest (needs credentials)
```

`monitor.py`, `postprocess.py`, `reference_rates.py` and the two Telegram scripts are safe to re-run; they rewrite `site/*.json`. `sync_supabase.py` requires both Supabase variables and raises otherwise (`:151`).

**Test**

```powershell
python -m pytest tests -q
```

`tests/stub_deps.py:18` replaces `requests` and `playwright` with stubs that raise on any call and `chdir`s into a temp directory, so the parser/logic tests need no browser, no network and do not touch the repo. CI does **not** run them (no test step in `update-rates.yml`).

**Lint.** No formatter or linter is configured; nothing enforces style.

**Release / deploy.** Push to `main` has no effect until the workflow is dispatched (Actions → "Update Tajik bank rates" → Run workflow, inputs `scan_mode`: `rub`|`daily`, optional `telegram_test`). The `collect` job re-runs everything, uploads the `collector-output` artifact (**1 day** retention, `update-rates.yml:112`) and the `site/` Pages artifact; the `deploy` job publishes Pages. Branch convention: `main` only, no tags, no versioning; deploy/rollback is "re-run or revert the commit".

## 7. Feature map — "where do I find X?"

| Feature / responsibility | Where | Notes |
|---|---|---|
| Monitored bank list, URLs, rate classes | `monitor.py:41` (`BANKS`) | 10 `BankConfig` records; canonical IDs live here, not in `config/banks.json` |
| Per-bank suitability / note shown in the dashboard | `monitor.py:28` (`BankConfig`) | `suitability` values: `direct_candidate`, `verify_app`, `experimental`, `wrong_rate_class`, `unsupported` |
| RUB buy/sell extraction from page text | `monitor.py:201` (`extract_rub_pair`) | takes the first 2-decimal-pair candidate; one-value rows yield `sell: null` |
| Spitamen's NBT-table-then-buy/sell special case | `monitor.py:182` | anchors on `Покупка Продажа ... RUB` to skip the NBT value |
| Plausibility window for a RUB rate | `monitor.py:156` (`valid_rub_rate`) | `0.05 ≤ TJS per RUB ≤ 0.20`; mirrored in `calculate_rates.py:22` and `postprocess.py:31` |
| Buy/sell column-swap protection | `monitor.py:172` (`normalize_pair`) | always `min`/`max`; the `pair_order` argument is now unused (see §8) |
| Rate-table timestamp parsing (dd.mm.yyyy + Russian months) | `monitor.py:123` | outputs ISO with `+05:00` (Asia/Dushanbe) |
| Browser collection of one bank | `monitor.py:300` | new context per bank, 35 s navigation timeout, `networkidle` best-effort |
| Clicking a rate-class tab / native `<select>` | `monitor.py:250`, `monitor.py:235` | buttons, tabs, options, comboboxes, selects |
| Last-good retention + `stale` stamping | `monitor.py:382` (`merge_last_good`) | `status: "stale"`, per-rate `stale: true` + `stale_from` |
| Change-only history log | `monitor.py:401` (`update_history`) | compares signatures (`:374`), keeps last 5000 |
| Amonatbank Remittances collector | `postprocess.py:208` | English page, clicks "Remittances"; overrides `monitor.py` result |
| Alif `/api/rates` collector (Transfers, Cash, card buy) | `postprocess.py:248` | `moneyTransferBuyValue`/`moneyTransferTradeValue`, `buyValue`/`sellValue`, `visaBuyValue` |
| USD/EUR Card Buy scraping | `postprocess.py:327` + `:135` | Oriyon "Картой", ActivBank "По карточкам" |
| Category remap (retail→cash, Vasl generic→cash) | `postprocess.py:365` (`normalize_existing`) | keeps the legacy app contract stable |
| NBT official rates from JSON API | `reference_rates.py:54` (`parse_nbt_api`) | normalizes by `Nominal` into `per_unit` |
| NBT official rates from HTML (fallback 1) | `reference_rates.py:76` (`parse_nbt_html`) | regex over tag-stripped text, per ISO code |
| NBT 7-day last-valid cache (fallback 2) | `reference_rates.py:199`, `:204` | writes `site/nbt_last_valid.json`, restores via Actions cache (`update-rates.yml:50`) |
| NBT commercial-bank card table (USD/EUR) | `reference_rates.py:139` | header-driven column detection (`:105`) survives reordering; legacy layout 0/9/10/13 |
| Alif fallback collectors (two implementations) | `reference_rates.py:315`, `alif_fallback.py:14` | second one overwrites `reference_rates.alif_api` on every scan |
| RUB-only scan path | `rub_reference.py:34` | reuses the previous NBT snapshot, fills only missing/stale transfer rates |
| Base-rate policy (own vs Alif vs last valid) | `calculate_rates.py:51` (`choose_base`) | `is_valid_direct_transfer` at `:32` rejects fallback banks, stale rows, buy ≥ sell |
| Coefficients per service/bank | `config/rate_rules.json:11-38` | T-Bank 0.987071-1.0 (`ibt` 1.0, `alif` 0.989748, `oriyon`/`activbank` 0.993049), Sberbank flat 0.985; applied at `calculate_rates.py:129` |
| Anomaly detection | `calculate_rates.py:110`, `:116-127`, `:138` | `MISSING_BASE`, `BASE_JUMP` (auto-falls back to Alif), `NBT_OUTLIER` |
| Anomaly thresholds | `config/rate_rules.json:40-51` | 5 % RUB base jump, NBT bounds for RUB/USD/EUR |
| Telegram anomaly warning | `telegram_warning.py:27` | reads `site/anomalies.json`; says "staged only, do not publish" |
| Telegram change digest | `telegram_notify.py:60`, `:123` | RUB per-1,000 threshold 0.005, card threshold 0.00005 |
| Telegram fallback-switch notice | `telegram_notify.py:213` | compares previous vs current `calculated_rates.json` `base_source_bank_code` |
| Public API contract | `publish_api.py:26` (`build_outputs`) | rates.json = T-Bank/Sberbank RUB only; nbt.json; banks.json = card rates; calculated.json = all rows + anomalies |
| Supabase staging + publish | `sync_supabase.py:150`, RPC `supabase_schema.sql:215` | preflight requires active `t-bank`/`sberbank` (`:106`) |
| Change detection before writing production rows | `supabase_schema.sql:299-304`, `:354-357`, `:426-429` | skips insert/revision/Realtime when the value is unchanged |
| Rescan cooldown RPC | `supabase_schema.sql:159`, `:199` | 300 s default; used by the Edge Function behind the dashboard button |
| Dashboard rendering | `site/app.js:13` (`load`), `:10` (API panel), `:12` (bank cards) | polls `results.json` and `api/*.json` with cache-busting |
| "Rescan rates" button | `site/app.js:14` | POSTs to the `rescan-rates` Edge Function, then polls up to 240 s |
| Page shell / styling | `site/index.html`, `site/styles.css` | `<meta name="robots" content="noindex,nofollow,noarchive">` |

**Common tasks**

- **Add a monitored bank** → add a `BankConfig` to `monitor.py:41` (`id`, `name`, `url`, `categories` as `(key, Russian label)` pairs, `suitability`, `note`); add coefficients for it under both services in `config/rate_rules.json:8-39`; if NBT publishes its card row, add its aliases to `BANK_NAME_MAP` (`reference_rates.py:26`); finally map the id to the production display name in the SQL `CASE` blocks (`supabase_schema.sql:265`, `:379`) and re-run the schema script.
- **Change a coefficient or rounding** → edit `config/rate_rules.json:11-38` / `:52-56` only; `calculate_rates.py` reads the file at runtime (`:9`) and stamps `rules_version` from `:2`.
- **Tighten/relax anomaly checks** → `config/rate_rules.json:40-51`; the code paths are `calculate_rates.py:116` (jump), `:136` (NBT bounds), `:110` (missing base).
- **Add a currency to NBT reference** → extend `NBT_CODES` and `CURRENCIES` (`reference_rates.py:24-25`), the `('RUB','USD','EUR','CNY','KZT')` loops in `calculate_rates.py:131` and `publish_api.py:42`, and `supabase_schema.sql:348`.
- **Add a field to the public API** → `publish_api.build_outputs` (`publish_api.py:26`) and the envelope at `:61`; the schema version lives at `:62`, so bump it if you break consumers.
- **Add a dashboard column/section** → `site/app.js` render functions (`:8-12`) plus a container in `site/index.html`; do not regenerate with `generate_pages.py` (it would replace the dashboard).
- **Change who gets alerted** → `TELEGRAM_CHAT_ID` repo secret; the diff logic is `telegram_notify.collect_changes` (`:60`) and `FIELDS`/`CATEGORIES` at `:16-17`.

## 8. Conventions & gotchas

- **Money units.** Every RUB value is TJS per **1 RUB** (`buy`, `base_rate`, `final_rate`) with a convenience `*_per_1000` sibling. The dashboard and Telegram print per 1,000; USD/EUR card values are per 1 unit. Confusing these is the #1 way to produce plausible-looking wrong data.
- **`stale` is load-bearing, not cosmetic.** `is_valid_direct_transfer` rejects any `transfer` record carrying `stale` or `fallback_source` (`calculate_rates.py:36`), and `publish_rate_calculation_run` maps `stale` to `verification_status = 'unverified'` (`supabase_schema.sql:282-286`). Tests lock this in (`tests/test_calculate_rates.py:138-150`).
- **`pair_order` is vestigial.** `BankConfig.pair_order` (`monitor.py:37`) is threaded through `extract_rub_pair` into `normalize_pair`, but `normalize_pair` ignores it and always sorts by min/max (`monitor.py:172-179`). Don't "fix" a column swap by setting `pair_order`; the min/max heuristic is deliberate (commit `c8095bd`), and `tests/test_monitor.py:69-71` still asserts the old `sell_buy` behavior even though the code no longer honors it.
- **`config/banks.json` is dead config.** No script opens it; canonical ids are `monitor.BANKS`, NBT name mapping is `reference_rates.BANK_NAME_MAP`, and display names are the SQL `CASE` blocks. Editing `config/banks.json` changes nothing (`grep` for it finds only `publish_api.py`'s *output* file `site/api/banks.json`).
- **`generate_pages.py` is orphaned.** CI never calls it, and its `main()` (`generate_pages.py:47`) overwrites `site/index.html` with a bare inline-CSS table page, destroying the real dashboard shell. Treat it as legacy/history.
- **`calculate_rates.py` and `alif_fallback.py` are written in dense one-statement-per-line style** (`def f(): return ...`). Diffs are hard to read; reformat deliberately or not at all, and keep the line-number landmarks used above.
- **Rate-change fallbacks happen in two places with different heuristics:** `rub_reference.py:34` (RUB-only scans, before calculation) and `calculate_rates.py:51` (base selection, every scan). Both can mark a rate `stale`/`fallback_source`; only the latter also writes `calculated_rates.json`.
- **Anomalies block publication, not staging.** `sync_supabase.py` always writes the run + staging rows, sets `status = needs_review`, and only calls the publish RPC when `anomaly_count == 0` (`:167`, `:186`); the RPC itself raises unless the run is `staged` with zero anomalies (`supabase_schema.sql:242`).
- **Timestamps for iOS must be Zulu.** `publish_rate_calculation_run` formats `YYYY-MM-DD"T"HH24:MI:SS"Z"` on purpose (`supabase_schema.sql:255-256`) for the Swift `MoneyTJJSONDecoder`; switching to `+05:00` breaks the app's date parsing (commits `da8b253`, `0ca812d`).
- **Bank display names are hard-coded in SQL** (Russian names for `exchange_rates`, slightly different ones per currency for card rates, `supabase_schema.sql:265-280`, `:379-416`). Renaming a bank means updating the SQL script and re-running it, or the apps will show a duplicate bank.
- **The committed `site/*.json` are snapshots, not fixtures.** `site/results.json` has `"generated_at": null` and the disclaimer `"Waiting for first GitHub Actions collection."` (`site/results.json:3-6`) while the bank blocks carry `2026-09-01` timestamps, and `site/api/*.json` are dated `2026-09-01T16:52:18+05:00`. `site/history.json` is `[]`. Don't assert on them.
- **Windows quirk:** `python` is the Microsoft Store alias on this machine and fails; use `py`, or a venv's `python.exe`. `playwright install --with-deps` is Linux-only — on Windows use `python -m playwright install chromium`.
- **Secrets hygiene:** `.gitignore` excludes `.env` and `.env.*` except `.env.example`; the Supabase URL and project ref are not secrets, the service-role key is.

## 9. Known issues / TODO / roadmap

No `TODO`/`FIXME` comments exist anywhere in the Python sources (grep returns nothing). The concrete issues are:

- **README schedule claim is stale.** `README.md:7` says "Runs automatically every **10 minutes** with GitHub Actions", and `docs/rate_sync_optimization.md:10` says "every 30 minutes", but the workflow has **no `schedule:` trigger** at all (`update-rates.yml:4-19` is `workflow_dispatch` only). Commit `f32db6a` removed the cron ("DB cron dispatches scans via edge functions"). The external scheduler/Edge Function (`rescan-rates`, `site/app.js:14`) is not in this repo.
  > UNKNOWN: the exact external cron cadence and where `rescan-rates` lives. Answering it needs the Supabase dashboard (Edge Functions + `pg_cron` jobs) for project `iufslbdtryxspuwsfbqn`.
- **A calculation test contradicts the current policy.** `tests/test_calculate_rates.py:75` (`test_non_fallback_missing_keeps_own_last_valid_not_alif`) expects a non-fallback bank with no quote to keep its own last-valid base, but `choose_base` returns the Alif base whenever `alif_base is not None` (`calculate_rates.py:63-64`), for every bank. By inspection this assertion should fail; the suite is not run in CI, so it may have gone unnoticed. (Not executed during this review — the task forbade running the pipeline.)
- **`config/banks.json` is unreferenced** (see §8) though `README.md:13` presents it as the source of canonical bank IDs.
- **`generate_pages.py` is dead code** that would overwrite the dashboard if run (§8).
- **Duplicated Alif extraction logic:** `reference_rates.parse_alif_payload` (`:256`) and `alif_fallback.scan` (`:14`) both walk `/api/rates` with different field preferences, and `alif_fallback.py` runs *after* `reference_rates.py` on daily scans, so its result wins.
- **Duplicated fallback state:** both `rub_reference.py` and `calculate_rates.py` invent `stale`/`fallback_source` flags, and `telegram_notify.py` re-derives "switched to fallback" from those flags (`:213`).
- **No tests in CI** and no lint step; `tests/` carries a hard-coded lookup for a non-existent `fixed/` directory (`tests/test_calculate_rates.py:7`).
- **Untracked `test_supabase_key.py`** (40 lines) is a manual probe with a placeholder key and the live project URL (`:6-7`, endpoint `transfer_services`, `:24`). It is not in `.gitignore` and should be deleted or ignored.
- **CI is fragile around Playwright installs.** Both jobs are pinned to `ubuntu-24.04` (`update-rates.yml:35`, `:121`) because `python -m playwright install --with-deps chromium` failed on the floating runner image (commit `af29ad6`), and `collector-output` retention was cut to 1 day (`:112`, commit `7c94ec0`) — download that artifact the same day. Neither change affects the published data.
- **`README.md` fallback description is narrower than the code:** it says Alif is the fallback "only for IBT, Spitamen and Vasl" (`README.md:15`), but `fallback_for` also contains `alif` and `humo` (`config/rate_rules.json:5`) and the code falls back for *all* banks when a direct quote is invalid.
- **Committed snapshot has both `generic` and `transfer` for `alif`** (`site/results.json`), a leftover from before `postprocess.py` started overriding it; a fresh run normalizes Amonat/Alif via `apply_special_rates` (`postprocess.py:386`).

## 10. Related projects

| Sibling folder | Relationship |
|---|---|
| `D:\My Projects\exchangerate` (iOS app, "MoneyTJ") | Primary consumer. Reads the Supabase tables this pipeline writes: `exchange_rates` and `app_configuration` / `national_bank_rates` in `exchangerate\exchangerate\Services\RemoteRateAPI.swift:79-101`, with Realtime listeners for the same three tables in `RateRealtimeUpdateListener.swift:262-264`. Its `tajikistanCardRatesConfigurationKey = "tajikistan_card_rates"` (`Utilities\MoneyTJConstants.swift:12`) is exactly the JSONB array produced by `publish_rate_calculation_run`. |
| `D:\My Projects\somoni-android` | Android twin of the same app family; `core-sync` decodes the same `app_configuration.tajikistan_card_rates` snapshot (DTO comment at `core-sync\src\main\kotlin\dev\shohlabs\somoni\sync\RemoteDtos.kt:91`, key constant at `app\src\main\kotlin\dev\shohlabs\somoni\data\sync\RateSyncService.kt:657`). |
| `D:\My Projects\somoni-news` | Sibling content feed for the same apps (RU/TG news on GitHub Pages); no data dependency, but same Supabase project and release cadence. |
| `D:\My Projects\shohrukh-akhmatov.github.io` | The account-level Pages site (Shoh Labs app marketing, `/somoni`, support/legal). This project deploys to a *separate* Pages project at `https://shohrukh-akhmatov.github.io/tajik-rate-monitor/`, so changes here never touch the marketing site. |
| Supabase project `iufslbdtryxspuwsfbqn` | Shared backend: `supabase_schema.sql` here also defines tables the iOS/Android apps depend on. Run that script with care — it changes auth helper functions, RLS policies and the publish RPC used in production. |
