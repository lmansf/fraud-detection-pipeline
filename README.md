# Fraud Detection Pipeline

A pipeline that generated synthetic Owl Park webstore checkouts, both legitimate and fraudulent, scored each one for fraud as it landed, and stored everything in Supabase (Postgres) so detection could be measured against an answer key.

> **Status: retired.** The pipeline ran from **October 14 to November 23, 2026** (the first and last checkouts in `raw_transactions`) and is no longer generating orders. Its final published numbers, from the November 15 snapshot, are on [loganmansfield.org/live](https://loganmansfield.org/live).

## What it did

- **Generated checkouts.** `generator/order_generator.py` played out windows of webstore traffic: normal guests plus five fraud patterns (card testing, stolen-card resale, gift-card cash-out, account takeover and fraud rings), at about 3% fraud.
- **Scored them with rules (chapter one).** Each checkout was scored in time order by hand-weighted rules (`rules-v0`, in the same script) that give reason codes, with a 150 ms timeout that fails open so a real guest is never left waiting. Over the last 30 published days the rules flagged about half the fraud and declined no legitimate orders.
- **Scored them with a real-time model (chapter two).** From November 14 a separate real-time model scored every checkout as it arrived and logged its fraud probability and scoring time to its own table (`realtime_fraud_audit`), beside the rules. In its first 24 hours live it caught 110 of 111 fraudulent orders, where the rules caught 52, at a cost of 25 good orders flagged out of 1,964.
- **Kept the answer key.** The true label for every order sits in `raw_fraud_truth`, with the date it would become known, the way a chargeback arrives weeks later.

## What is in this repo, and what isn't

| Part | In this repo? |
| --- | --- |
| Checkout generator and the `rules-v0` scorer | Yes: `generator/order_generator.py` |
| Shopify catalog sync and seed customer pools | Yes: `generator/sync_shopify_catalog.py`, `data/seed/` |
| Raw table definitions | Yes: `sql/001_raw_tables.sql` |
| Real-time model code and its orchestration | No, not published here |
| Aggregated results | On [loganmansfield.org/live](https://loganmansfield.org/live); the read-only query that built them is in the portfolio repo (`scripts/fraud-snapshot.sql`) |

## Repository layout

| Path | Description |
| --- | --- |
| `generator/order_generator.py` | Scheduled job: simulates a window of orders (normal guests plus fraud episodes), scores them, and writes them to Supabase. |
| `generator/sync_shopify_catalog.py` | Refreshes `data/seed/shopify_catalog.csv` from the Owl Park Shopify store. The generator only sells what is in that file. |
| `sql/001_raw_tables.sql` | DDL for the Supabase raw tables: `raw_transactions`, `raw_fraud_decisions`, `raw_checkout_responses`, `raw_fraud_truth`. |
| `data/seed/` | The Shopify product catalog snapshot (`shopify_catalog.csv`, real products and prices), synthetic guests and fraudster identities, and `make_customers.py`, which regenerates the customer pools. Everything except the catalog is fake. |
| `docs/` | Project documentation (see below). |

## Documentation

- [Architecture](docs/architecture.md): pipeline stages and how data moves between them.
- [Data generation](docs/data-generation.md): how the normal and fraud order generators work, plus the order schema.
- [Contributing](docs/contributing.md): environment setup and working conventions.

## Getting started

### Prerequisites

- Python 3
- `psycopg2-binary`
- A Supabase project with the tables from `sql/001_raw_tables.sql`

### Running the generator

```bash
pip install psycopg2-binary
export SUPABASE_DB_PASSWORD=...   # the Supabase database password; never commit it
python generator/order_generator.py --dry-run              # generate and print a summary, write nothing
python generator/order_generator.py --window-minutes 60    # simulate an hour and write it to Supabase
```

| Environment variable | Purpose |
| --- | --- |
| `SUPABASE_DB_PASSWORD` | Password for the Supabase Postgres user the generator connects as. Required unless `--dry-run`. |
| `SHOPIFY_STORE_DOMAIN`, `SHOPIFY_ADMIN_TOKEN` | Only for `sync_shopify_catalog.py`. |

Other options: `--orders-per-hour` (default 120), `--fraud-share` (default 0.03) and `--seed` (blank gives a different run each time).

### Refreshing the product catalog

Generated orders use the real Owl Park Shopify products, with their Shopify product and variant ids on every cart line, so simulated and real orders share one product key. When products or prices change in Shopify, refresh the snapshot and commit it:

```bash
export SHOPIFY_STORE_DOMAIN=<store>.myshopify.com
export SHOPIFY_ADMIN_TOKEN=...   # Admin API token with read_products; never commit it
python generator/sync_shopify_catalog.py
```

`--from-json products.json` builds the file from a saved Admin GraphQL `products` response instead. Only `ACTIVE` products are sold by the generator.

## Timeline

- **Oct 9 to 11, 2026:** documentation scaffold, seed catalog and customers, first generator notebooks.
- **Oct 14:** first checkout written to Supabase.
- **Nov 5:** the generator moved to Supabase only.
- **Nov 14:** orders switched to the real Owl Park Shopify catalog; the real-time model started scoring live beside the rules.
- **Nov 15:** last daily snapshot published to the portfolio site.
- **Nov 23:** last checkout; the project was retired.
