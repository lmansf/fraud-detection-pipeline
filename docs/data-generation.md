# Data Generation

> Both order types come from `generator/order_generator.py`. The generator ran from Oct 14 to Nov 23, 2026; the project is now retired.

## Normal Order Generator

**Code:** `generator/order_generator.py`

Generates synthetic legitimate orders.

- **Parameters:** `--window-minutes` (default 60), `--orders-per-hour` (default 120), `--seed` (blank gives a different run each time), `--dry-run`.
- **Distributions and assumptions:** guests come from `data/seed/real_customers.csv` and buy day tickets for their party, sometimes annual passes or an event night, with occasional add-ons (see Products below).
- **Output:** rows in `raw_transactions`, `raw_fraud_decisions`, `raw_checkout_responses` and `raw_fraud_truth`, written in one transaction.

## Fraud Order Generator

**Code:** `generator/order_generator.py`

Generates synthetic fraudulent orders.

- **Parameters:** `--fraud-share` (default 0.03) sets the target share of orders that are fraud. Each fraud episode plays out over a few minutes, like a real attack.
- **Fraud patterns modeled** (share of episodes in brackets):

  | Pattern | What the generator does |
  | --- | --- |
  | Card testing (25%) | One device tries 5 to 12 different stolen cards on the store's three cheapest items, 15 to 90 seconds apart, as a guest checkout |
  | Stolen-card resale (25%) | One or two bulk orders of 6 to 16 day tickets for a peak date, sometimes with event tickets |
  | Gift-card cash-out (20%) | One to three orders of the largest gift cards, sent to throwaway email addresses |
  | Account takeover (15%) | A real guest's account, on a new device and location, buys the dearest gift card, annual passes or bulk tickets |
  | Fraud ring (15%) | Three to six members of one ring buy 4 to 8 peak-date tickets each, minutes apart |

  A pattern whose products the store doesn't sell is switched off for that run and named in the log.

- **Output:** the same four raw tables; the pattern and true label go to `raw_fraud_truth`.

## Products

Every cart line comes from the real Owl Park Shopify catalog in `data/seed/shopify_catalog.csv` (refresh it with `generator/sync_shopify_catalog.py`). Only `ACTIVE` variants are sold.

- **Mapping:** the sync script gives each Shopify product a `product_type`: gift cards are `gift_card`, products tagged `annual` or `pass` are `annual_pass`, tagged `day` are `day_ticket`, other tickets are `event_ticket`, and anything else takes its Shopify product type (for example `merch`). Normal guests buy day tickets for their party, sometimes annual passes or an event night; any other type is sold as an occasional add-on, so new Shopify products show up in the data after a sync.
- **Fraud patterns follow the catalog:** card testers buy the cheapest items, resellers and fraud rings buy day tickets in bulk for peak dates, account takeovers buy the dearest annual pass or gift card. A pattern whose products the store doesn't sell is switched off for the run and named in the log; `gift_card_cashout` is off while the store has no gift card.
- **Value rules scale with price:** the `HIGH_ORDER_VALUE` and `HIGH_VALUE_GIFT_CARDS` thresholds are 11 and 3 day tickets, which matches the old $1,500 and $400 under the made-up catalog.
- **Cart line fields:** `sku`, `product_name`, `product_type`, `shopify_product_id`, `shopify_variant_id`, `product_handle`, `catalog_synced_at`, `qty`, `list_price` (Shopify compare-at price, or the price when there is none), `unit_price`, `line_discount`, `line_total`, `attributes`. The Shopify ids join generated lines to real Shopify order lines; price, list price, category and quantity per line are there for per-product models and policies later.
- **History:** rows written before this change use the old made-up SKUs (`DAY-1-PEAK-ADULT` and so on) and have no Shopify ids. Filter on `shopify_variant_id` being present to get catalog-based rows only.

## Order schema

Normal and fraud orders share one schema: the columns of the four raw tables in `sql/001_raw_tables.sql`.

## Reproducibility

Pass `--seed N` to make a run repeatable: the generator uses one `random.Random(N)` for every draw. With no seed, each run is different.
