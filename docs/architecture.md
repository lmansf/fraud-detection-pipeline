# Architecture

> The project is retired (it ran Oct 14 to Nov 23, 2026). This page records how far each stage got. The original plan drew separate generate, combine, feature and model stages; in the end the generator, the rules features and the rules scorer live in one script, and the real-time model ran outside this repo.

## Overview

```
┌──────────────────────────┐
│ Normal Order Generator   │──┐
└──────────────────────────┘  │    ┌──────────────────┐    ┌────────────────────┐    ┌──────────────────┐
                              ├──▶ │ Combine & label  │──▶ │ Feature engineering│──▶ │ Model / scoring  │
┌──────────────────────────┐  │    └──────────────────┘    └────────────────────┘    └──────────────────┘
│ Fraud Order Generator    │──┘
└──────────────────────────┘
```

## Stages

### 1. Data generation

Two generators produce synthetic orders: one for legitimate traffic and one for fraudulent traffic. Both should write orders in the same schema so the outputs can be combined. See [data-generation.md](data-generation.md).

- **Implemented in:** `generator/order_generator.py` (normal and fraud orders in one run)
- **Output:** the Supabase raw tables in `sql/001_raw_tables.sql`

### 2. Combine and label

Merges the two generated datasets into one dataset with an `is_fraud` label.

- **Status:** done inside the generator: normal and fraud orders are written together in one run, and each order's true label goes to `raw_fraud_truth`.

### 3. Feature engineering

Turns raw order records into model features. Examples might include order velocity, mismatches between billing and shipping, and account age.

- **Status:** the rules scorer computes its features per order in `features()` in `generator/order_generator.py` (device velocity, distinct cards per device, headless browser, gift-card share, IP and billing mismatch, account age, guest names, order total). The real-time model's features are not in this repo.

### 4. Modeling and scoring

Trains and evaluates a fraud classifier, then scores new orders.

- **Rules (`rules-v0`):** in `generator/order_generator.py`; scores 0 to 1, reviews from 0.60, declines from 0.85, and fails open after 150 ms.
- **Real-time model:** scored every checkout live from Nov 14 to Nov 23, 2026 and logged to `realtime_fraud_audit`; its code is not published here.

## Open questions

- What fraud-to-normal ratio should the combined dataset use?
