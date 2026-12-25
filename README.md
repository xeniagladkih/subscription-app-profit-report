# Subscription App Profit Report — Sample

A sample monthly profit report for a subscription mobile app, built on **synthetic data** for a fictional fitness app, "FitPulse".

**[Open the report (PDF)](FitPulse-sample-profit-report.pdf)**

## What it answers

Most small app teams look at three different numbers: what RevenueCat shows, what Apple and Google actually pay out, and what ad platforms claim. This report puts them together.

1. **Where the money went.** A bridge from gross sales to net profit: VAT, store fees, refunds, currency conversion, ad spend, servers and team.
2. **Store payout reconciliation.** RevenueCat's estimated proceeds compared with actual App Store and Google Play payouts, month by month, with the gap explained.
3. **Ad payback by channel.** Cumulative net revenue per paying user against the cost to acquire them, for Meta, Apple Ads and TikTok.
4. **Cash forecast.** Six months ahead, accounting for the delay between a sales month and the store payout.

## Key findings (sample data)

- FitPulse sold about $448K of subscriptions in 2026 but kept about $23K as net profit (5.2% of sales).
- The stores paid about $15K (4.4%) less than RevenueCat's estimated proceeds, mostly due to refunds.
- Apple Ads paid back in 8 months and Meta in 11. TikTok did not pay back within 12 months, despite about $31K of spend.

## Data

The `data/` folder holds the synthetic monthly inputs:

| File | Contents |
| --- | --- |
| `monthly_pnl.csv` | Monthly P&L, 2026 |
| `revenue_reconciliation.csv` | RevenueCat proceeds vs actual payouts by store |
| `ad_spend.csv` | Monthly ad spend by channel |
| `cohort_payback.csv` | Cumulative net revenue per paying user by months since install |
| `cash_forecast.csv` | January–June 2027 cash forecast |

All figures are made up for demonstration and do not describe any real company.

## Contact

Kseniya Gladkih, financial analytics engineer, Cannes, France.
If you run a subscription app and want this analysis on your own numbers, get in touch on X: [@kseniya_gladkih](https://x.com/kseniya_gladkih).
