# ATom Split — free bill splitting

Split any trip or party bill. ATom Split works out who owes whom, reduces it to the fewest payments, and hands you a UPI pay link or QR for each settlement. Everything runs in your browser: no signup, no backend, your data never leaves your device.

**Live:** https://aicodedecode.github.io/atom-split/

## Features

- People list with UPI IDs; each person's UPI turns their settlements into one-tap pay links
- Expenses with a payer, split equally among selected people or by exact amounts
- Balances for everyone: what they paid, what they owe, net position
- Settle up in the fewest payments, each with a Pay link, a scan-to-pay UPI QR and a copy fallback
- One-tap WhatsApp summary of the whole split
- Amounts handled in paise so ₹100.01 splits correctly
- Autosaves to your browser; New split clears it on confirm

## Stack

Plain HTML, CSS and vanilla JS in one file. No build step, no dependencies (the only external requests are Google Fonts and a QR generator from a CDN). Deployed on GitHub Pages.

Part of the [ATom Tools](https://aicodedecode.github.io/portfolio/) suite by [ProfitAI](https://profitai.in).

Also in the suite: [ATom Invoice](https://aicodedecode.github.io/atom-invoice/) — free GST invoices, quotations and receipts.
