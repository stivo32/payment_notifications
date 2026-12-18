# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Long-running Python service that polls Stripe for `checkout.session.completed` events, sends Telegram notifications enriched with Supabase user data, and appends each purchase as a row to a Google Sheets spreadsheet (one tab per month plus a `Summary` tab). Designed to run as a systemd service on Raspberry Pi (`stripe-notifier.service`).

## Setup

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# fill in .env
```

## Commands

```bash
# Run service
python main.py

# Run all tests
pytest -v

# Run single test file
pytest tests/test_main.py -v

# Run single test
pytest tests/test_main.py::test_poll_cycle_processes_new_event -v

# Backfill historical purchases into Google Sheets (skips events already in sheets_exported_events)
python backfill_sheets.py --since 2024-06-08 --dry-run
python backfill_sheets.py --since 2024-06-08

# Rebuild Summary tab from all existing YYYY-MM tabs
python backfill_sheets.py --sync-summary

# Recalculate total_revenue in SQLite from Stripe history
python backfill_revenue.py --since 2024-06-08 --dry-run
```

## Architecture

The poll loop (`main.py:run_poll_cycle`) ties together five stateless modules. Per event: look up user → mark processed → bump `total_revenue` → send Telegram → fetch product/fee/country → append Sheets row.

- **`stripe_client`** — `fetch_new_events` gets `checkout.session.completed` events since a Unix timestamp (`stripe.Event.list`, auto-pagination); `fetch_product_name(price_id)` resolves product name via `stripe.Price` (in-process cache, falls back to the price ID); `fetch_stripe_fee(payment_intent_id)` reads fee from `latest_charge.balance_transaction` (`None` on error)
- **`supabase_client`** — `get_user` looks up `users` by `user_id` from `session.metadata`; `get_purchase_country` reads `buyer_country` from `purchase_logs` by `checkout_session_id`. Both return `None` on miss or error
- **`message_formatter`** — pure function, builds Telegram message text from session + optional user dict + running total revenue
- **`telegram_client`** — POSTs to Telegram Bot API with exponential-backoff retry (3 attempts); logs and drops message after all retries fail
- **`sheets_client`** — `gspread` with a service account (client cached in module global). See below

**`State`** (`state.py`) is a SQLite wrapper with three tables:
- `processed_events` — deduplication by Stripe event ID (prevents reprocessing on restart)
- `state` — KV store: `last_event_created` (lower bound for next Stripe poll) and `total_revenue` (running sum shown in Telegram)
- `sheets_exported_events` — event IDs successfully written to Sheets; filled by both the poll loop and `backfill_sheets.py`, read by the backfill to skip rows already present

### Google Sheets layout

- One worksheet per month, named `YYYY-MM` (UTC of `event.created`), created on demand. Columns: `#, Purchased, Email, Product, Country, Amount, Stripe Fee, Net, Session ID, Payment Intent ID`. Amounts in major units (`amount_total / 100`); Fee/Net blank when the fee lookup failed
- `Summary` worksheet: row 1 header (`Month, Total Amount, Total Net, Stripe Fee`), row 2 `Total` with `=SUM(B3:B)` etc., then one row per month with `=SUM('YYYY-MM'!F2:F)`-style formulas. If header/Total row are missing or wrong, the tab is cleared and rewritten. If no `Summary` tab exists, the first worksheet is renamed to `Summary`
- A new month tab adds its row to `Summary` automatically; `sync_summary_sheet()` rebuilds `Summary` from scratch from all `YYYY-MM` tabs (sorted)
- `append_row` (returns success bool) and `sync_summary_sheet` catch and log all exceptions — a Sheets failure never blocks Telegram or the poll loop

On first run, `last_event_created` defaults to `now - 24h`.

**`config.py`** loads all env vars at import time; missing required vars raise `RuntimeError` immediately at startup. Required: Stripe, Supabase, Telegram keys plus `GOOGLE_SERVICE_ACCOUNT_JSON` (path to service-account key file) and `GOOGLE_SPREADSHEET_ID`. The spreadsheet must be shared with the service account's email.

Design specs and plans for each feature live in `docs/superpowers/specs/` and `docs/superpowers/plans/`.

## Key behaviours to preserve

- `run_poll_cycle` catches all exceptions and logs them — the outer `while True` loop must never crash
- `state.mark_processed` uses `INSERT OR IGNORE`, so duplicate events are safe even under concurrent scenarios
- Stripe events are filtered server-side by `created >= since_timestamp`; the event ID check in `is_processed` is a second safety net
- Telegram is sent before the Sheets write; enrichment lookups (product, fee, country) happen after Telegram so they can't delay the notification
- `sheets_client.append_row` returns `True`/`False`; callers call `state.mark_sheets_exported` only on `True`. A failed write stays unmarked so `backfill_sheets.py` can fill the gap later without duplicating rows
- `user_id` comes from `session.metadata`, not from the Stripe customer object — if `metadata.user_id` is absent, Supabase is not queried and the message is still sent
