# Order Desk

A clickable demo of a small internal order app that replaces shared Excel files.

**Live demo:** https://drdr1.github.io/order-desk/

What it shows:

- One place where an order is created and moves through its steps, with a history of who changed what.
- Three logins (office, warehouse, manager). Each sees only the steps it works on; the warehouse never sees prices.
- An overwrite test: when two people edit the same order, the second save is stopped and both versions are shown.
- A manager dashboard: open orders, late orders, delivered this week.
- Excel/CSV import with a row-by-row check (missing customer, duplicates, unreadable dates) before anything is imported.

This is a front-end demo with made-up data. It runs entirely in the browser; nothing is uploaded or saved, and a reload resets it. A production version keeps the data in PostgreSQL behind a server with per-user passwords.
