# MaterialWise

[![build](https://github.com/ameniarouri-ops/MaterialWise/actions/workflows/build.yml/badge.svg)](https://github.com/ameniarouri-ops/MaterialWise/actions/workflows/build.yml)

**Build smarter. Spend less.**

MaterialWise is a construction and renovation budget-planning MVP. It helps homeowners estimate quantities, compare material options, and understand how choices affect a project budget.

## Current MVP

- Room/floor area and quantity calculations
- Editable material catalog with illustrative sample prices
- Material comparison by price, durability, maintenance, and finish
- Waste allowance and labor/transport cost estimates
- Three budget scenarios: economy, balanced, and premium
- Editable assumptions and instant recalculation
- Responsive interface

## Important limitations

- Sample prices are placeholders for demonstration, not live Tunisian market quotes.
- Prices, durability ratings, and maintenance labels must be verified with suppliers and qualified professionals before purchase.
- Estimates are planning aids, not quotations, bills of quantities, structural advice, or construction approvals.
- The current version runs locally in the browser and does not transmit project data to a server.

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

## Build

```bash
npm run build
npm run preview
```

## Stack

- TypeScript
- React
- Vite
- CSS

## Roadmap

- Add a supplier price import workflow with source and update dates
- Add Tunisia-specific units, currencies, and verified supplier catalogs
- Add room-by-room project budgets and printable reports
- Add lifecycle-cost and environmental-impact comparisons
- Add project save/export functionality

## License

MIT
