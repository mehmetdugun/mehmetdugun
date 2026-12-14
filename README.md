# Hi, I'm Mehmet 👋

I build internal tools that automate e-commerce logistics operations.

## 📦 Return Shipments Monitoring (private, in production)

A web dashboard that tracks cross-border return shipments end to end, from the
moment a return arrives at the warehouse until it ships back out.

**What it does**
- Pulls return shipments, invoices and labels from a warehouse management
  system on a schedule, and gives each return a computed status
  (awaiting label, ready to ship, dispose candidate, invoice missing…)
- Action list: flags returns that need attention the same day, such as a
  missing label, an unpaid invoice, or a record missing from the manual log
- Pallet batches: groups returns into outbound shipments, with totals for
  units, weight and value, plus an Excel export
- AI-assisted customs classification: suggests a 10-digit US HTS code,
  a safe declaration name and the country of origin for each product, checks
  them against the official tariff schedule, and keeps a human approval step
- Built for reliability: in-place sheet writes, timeout guards, daily backups,
  a "data is stale" warning and caching (panel load went from ~15 s to ~2 s)

**Tech:** Google Apps Script · JavaScript · Google Sheets · REST APIs ·
Claude API · SheetJS

*The source code is private because it is used internally.*
