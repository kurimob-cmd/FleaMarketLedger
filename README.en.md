# Flea Market Ledger

A browser-only ledger for tracking flea-market listings, sales, and profit.
No sign-up, no server — records are stored only in your browser (localStorage).

**Use it: https://kurimob-cmd.github.io/FleaMarketLedger/**

[日本語 README](README.md)

## Features

- **Listing records**: item name, platform, listing date, listing price, and cost
- **Platforms**: Mercari / Rakuma / Yahoo! Auctions / Yahoo! Flea Market / Other (fees auto-calculated from typical rates, editable)
- **Automatic profit**: sold price − fee − shipping − packing − cost, plus a live estimated-profit preview while you type
- **Status tracking**: Listed / Sold / Cancelled, days listed, and a highlight for items unsold for 30+ days. The item list is automatically paged to fit your screen height — use the "Newer / Older" buttons to flip pages (totals always cover all items)
- **Monthly & yearly summaries**: items sold, sales, fees, cost, and profit per month, with a by-month table. Yearly profit helps at tax time
- **CSV export & import**: for spreadsheets, backup, and migration
- **Japanese / English UI**: toggle at the top right (your data stays untouched)

## How to use

1. Tap "＋" at the bottom right to add a listing
2. When it sells, open the item, set the status to Sold, and enter the sold price and shipping (the fee is calculated for you)
3. Check the Summary tab for monthly and yearly profit

## About your data

- Data lives in your browser's localStorage and is never sent to a server.
- Clearing browser data erases the records, so export a CSV from time to time.

## Tech note

- A single `index.html`. No build step; ready for GitHub Pages as-is.
