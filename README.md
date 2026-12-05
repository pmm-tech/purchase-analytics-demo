# Purchase Analytic — UI/UX prototype (demo)

A **sanitized** build of the purchase-analytics UI/UX prototype, published so it
can be reviewed in a browser.

**All data in this build is synthetic.** Category names, SKU counts, stock and
purchase-order figures, warehouse provenance and operator names are invented for
the demo. No production or client data is present.

Two surfaces:
- **Mobile app** — exception list (six-month budget card, coverage-sorted PESAN with a
  *tercukupi* percentage and a *Terendah* / *Tertinggi* button, a "sudah dicek" group),
  purchase recap (the nota first: supplier, amount, cash/giro, due date and the month's
  remaining budget; then category lines), nota history with filters (supplier, both
  dates, parent category, giro status), void and "giro terbit", row detail with
  per-stage percentages, cycle comparison by nota date or receipt date, profile, and
  **Statistik** (Jakarta/Medan totals, remaining budget, a group pie by Rp or Qty)
- **Backoffice portal** — claim queue, persons, devices, a read-only seasonal target
  editor with proposals, Excel import, target audit and a season calendar, budget
  (every input with a hand-picked date)
- **Design language** — the token set, lane/stamp library and measured contrast

**What's new (2026-12-05, rev1):** the season calendar locks only the periods
that are past — the current and future periods can be corrected in season and start
date, the old entry kept as superseded, the current period is marked *sekarang* on the
year bar, and an edit that moves today's season confirms *Musim aktif berubah … berlaku
segera* and applies at once. On the phone, Qty nota moved to its own half-width row
under the nominal, so no field or focus ring overflows a 360dp card.

**Earlier (2026-12-05):** Resolved 54–60 — a recap can be saved as a **draft**
(supplier and nota date only, finished later by the same person, pinned above the
history), the nota carries a typed **qty nota** with a *Jumlah baris / qty nota* check
and a *Qty tidak cocok* badge, and every target is now **seasonal** (Ramai / Normal /
Sepi on one admin-set calendar; the *Tanggal hari ini* simulator control steps across
the 1 Dec 2026 boundary). The portal's target editor is read-only across all three
seasons, changes go through **proposals** that a second admin must approve, targets
can be imported from an Excel template, every change lands in **Riwayat target**, and
the **Kalender musim** hatches uncovered days as *Normal (bawaan)*. Two seeded admins
and an admin switcher make the four-eyes rule demoable; approving the pending proposal
moves a lane on the phone in the same browser.

**Earlier (2026-12-04):** the demo-video answers — PESAN sorts by coverage, lowest
first, with each row showing *tercukupi N%* beside its *kurang*; the budget card on
home and Statistik spans six payment months (a month without a base reads —); and the
recap history gains an independent *Jatuh tempo / bayar* date chip (giro by due date,
cash by nota date). The seeded PESAN pair is tuned to show the trade users chose: a
nearly empty category (10%, smaller shortfall) sorts above a half-empty one (50%,
larger shortfall).

**Earlier (2026-12-01):** the second demo's feedback and a Statistik screen — dated
budget inputs, sorting the PESAN lane, a home budget card, recap history filters
(supplier, nota date, parent category, giro status), marking a giro as issued, and
Statistik under Profil. Supplier origins and the category groups are invented too.

**Earlier (2026-11-29):** the user feedback from the November demo — the nota
step, the nota ledger, "sudah dicek", percentages per stage, the receipt-date view,
and a read-only budget by payment month. Supplier names, amounts and budget figures
are invented too.

Deep links work, e.g. `?surface=mobile&screen=statistics`, `?surface=mobile&screen=recap-history`
or `?surface=portal&screen=budget`.

This repository contains only build output. Source and the real dataset live in
the private repository.
