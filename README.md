# Restaurant Management Software — Demo

A complete, fully offline restaurant management software demo. Built for a buffet restaurant with two branches — covering everything from the counter bill to the warehouse, the supplier, and the yearly profit & loss.

> **Note:** This is a working demo with sample data. Open `index.html` in any browser — no installation, no internet needed.

## Live Demo

Enable GitHub Pages on this repository (Settings → Pages → main branch, root) and the demo runs at:

`https://<your-username>.github.io/restaurant-management-software-demo/`

## What it covers

**Billing / POS**
- Buffet billing with day-based auto pricing (Sun ৳790 / Mon–Thu ৳850 / Fri–Sat ৳900)
- Group / party billing — bill 300 guests in one click
- Payment method recorded before the bill (Cash / Card / bKash / Nagad)
- Split bill by number of people (2–10), each share paid separately
- Extra items in one tap (paan, coffee, ice cream, soft drinks)
- Customer phone number required at billing — repeat customers recognised automatically
- Printed receipt after every bill

**Advance & Refund**
- Advance kept in a separate ledger — return it later even if it was forgotten on the bill
- Refund on a paid bill with reason and manager approval, full history in reports

**Warehouse & Stock**
- Multi-warehouse (unlimited warehouses, unlimited products)
- Product Master — save a product once with default unit and price
- Daily Purchase — tap product, enter quantity, save (daily volume ৳50,000–1,00,000)
- Supplier ledger — how much paid, how much due, per supplier; overpayment blocked
- Stock transfer between warehouses with challan number
- Low-stock alerts with reorder suggestion

**Expenses, Staff & Payroll**
- All expenses (rent, salary, gas, electricity, bazar) with receipts and approval
- Staff attendance, shifts, auto monthly salary, payslip, role-based login
- Branch isolation — Mirpur staff cannot see Uttara data; Head Office sees both

**Analytics & P&L**
- Daily, 7-day, monthly, 3-month, yearly and multi-year profit & loss
- Shift report — lunch and dinner separately, plus whole-day total sale
- Day Close — the day's accounts close the same day, leftover stock carries forward
- Monthly branch consolidation — one-click combined summary of both branches

## Offline by design

- No internet needed to run — all data stays on the local machine
- Monthly branch reports are shared by encrypted export file (pen drive), then combined at the head office
- Automatic local backup

## How to use

1. Download or clone this repository.
2. Open `index.html` in a browser.
3. Log in with PIN `1234`.
4. Start from the Dashboard, then try Billing, Daily Purchase, Warehouse, and Analytics.

## Tech

- Single-file HTML app — HTML, CSS, JavaScript
- No framework, no build step, no server

## Built by

**Synvora IT** — Dhaka, Bangladesh
Website: https://synvorait.com · Email: contact@synvorait.com
