# Salt Refill Tracker

A Home Assistant system that tracks water softener salt refills using an NFC tag. Scan the tag each time you refill, and a dashboard gauge counts down to the next estimated refill based on your learned average.

## How It Works

1. Scan the NFC tag when you refill salt
2. The automation logs the date, updates the running average, and sends a notification
3. A gauge on the Utility Room dashboard counts down from your average interval to 0

## Current Configuration

| Setting | Value |
|---|---|
| NFC tag ID | `salt_refill_nfc` |
| Starting average | 38 days |
| Notification service(s) | `notify.mobile_app_YOUR_PHONE` |

## Helpers (created via Settings → Helpers)

| Entity | Type | Purpose |
|---|---|---|
| `input_datetime.salt_last_refill_date` | Date & time | Timestamp of last refill |
| `input_number.salt_average_days` | Number (1–120, step 0.1) | Running average interval |
| `input_number.salt_refill_count` | Number (0–1000, step 1) | Total number of refills |

## Template Sensors (created via Settings → Helpers → Template sensor)

| Entity | Purpose |
|---|---|
| `sensor.salt_days_since_refill` | Days elapsed since last scan |
| `sensor.salt_days_remaining` | Days remaining until next estimated refill |

See `templates.yaml` for the template code.

## Automation

**Name:** Tag Salt Refill is scanned
**Trigger:** NFC tag `salt_refill_nfc`

See `automation.yaml` for the full automation code.

## Dashboard Card

A **Gauge Card Pro** on the Utility Room dashboard shows the countdown.

Gauge Card Pro is a custom card and must be installed via HACS before the card will work:

1. Install [HACS](https://hacs.xyz) if not already installed
2. In HACS, go to **Frontend** and search for `Gauge Card Pro`
3. Install it and restart Home Assistant

See `dashboard-card.yaml` for the card code.

## How the Learning Works

Each scan updates the running average using:

```
new_average = (old_average × refill_count + days_since_last) / (refill_count + 1)
```

The first scan keeps the default of 38 days. After 4–5 refills the average will closely reflect actual usage.
