# ShopLedger

## Stack

- Node.js with CommonJS, Express 4, and `body-parser` for JSON requests.
- Static HTML, CSS, and vanilla JavaScript served from `public/`.
- File-backed JSON storage in `data/db.json`.

## Module map

- `routes/customers.js` lists customers and recent khata settlements and records new settlements.
- `routes/orders.js` lists, retrieves, creates, and cancels orders.
- `routes/products.js` lists and filters products with stock and GST details and lists active coupons.
- `routes/reports.js` exposes the dashboard, GST reconciliation, cart pricing preview, and key-protected data export.
- `lib/coupons.js` normalizes and validates coupon codes, calculates discounts, and lists active coupons.
- `lib/dates.js` formats and normalizes dates and derives fiscal-year labels.
- `lib/inventory.js` looks up products, checks sellable stock, updates stock and reservations, and summarizes inventory.
- `lib/invoice.js` computes invoice figures and renders printable HTML invoices.
- `lib/ledger.js` manages khata balances, credit limits, order debits and reversals, and settlements.
- `lib/orders.js` adds, retrieves, filters, and cancels orders.
- `lib/pricing.js` calculates order totals by apportioning coupon discounts before computing GST per line.
- `lib/reports.js` aggregates dashboard figures and compares invoice totals and GST with recorded order figures.
- `lib/store.js` reads and writes `data/db.json`, fills in missing data structures, and maintains the audit log.
- `lib/tax.js` resolves item GST rates and splits GST into CGST and SGST.

## Commands

- Start the app with `npm start` (`node server.js`). The default port is 3000 and `PORT` can override it.
- Run tests with `node --test`.

## Rules

1. Write characterization tests before changing behaviour.
2. Change only the modules the ticket is about.
3. Use in-memory data in tests. Tests must never read or write `data/db.json`.
4. Add no dependencies.
5. Make the smallest fix that works.

## Current ticket

The invoice total and GST breakdown do not match what the customer was billed.
Change `lib/invoice.js`. Change `lib/tax.js` only if truly needed.
