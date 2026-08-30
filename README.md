# Pool Leak Drip Calculator (with Cost)

[Live demo](https://playground.robotictom.com/pool-leak-calculator/)

Open `index.html` in a browser. Built with Bootstrap 5; everything runs client-side.

## Inputs
- **Drip size (ml)**: Small `0.05` or Large `0.25`
- **Drip rate (seconds between drips)**: slider 1–30
- **Charge per 100 gallons**: default `0.88724`, editable; this field is never rounded.

## Calculations
- **Gallons per hour (GPH)**: `(3600 / t) × d ÷ 3785`
- **Gallons per day**: `GPH × 24`
- **Gallons per week**: `GPH × 24 × 7`
- **Gallons per month**: `GPH × 24 × 30` (30-day month)
- **Cost** for each period = `gallons × (charge_per_100 / 100)` and is formatted as USD with two decimals.

A simple pipe-and-drop animation reflects the selected size and rate.
