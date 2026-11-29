# Purchase Analytic — UI/UX prototype (demo)

A **sanitized** build of the purchase-analytics UI/UX prototype, published so it
can be reviewed in a browser.

**All data in this build is synthetic.** Category names, SKU counts, stock and
purchase-order figures, warehouse provenance and operator names are invented for
the demo. No production or client data is present.

Two surfaces:
- **Mobile app** — exception list (with a "sudah dicek" group), purchase recap (the
  nota first: supplier, amount, cash/giro, due date and the month's remaining budget;
  then category lines), nota history with void, row detail with per-stage percentages,
  cycle comparison by nota date or receipt date, profile
- **Backoffice portal** — claim queue, persons, devices, target (par) editor, budget
- **Design language** — the token set, lane/stamp library and measured contrast

**What's new (2026-11-29):** the user feedback from the November demo — the nota
step, the nota ledger, "sudah dicek", percentages per stage, the receipt-date view,
and a read-only budget by payment month. Supplier names, amounts and budget figures
are invented too.

Deep links work, e.g. `?surface=mobile&screen=recap` or `?surface=portal&screen=budget`.

This repository contains only build output. Source and the real dataset live in
the private repository.
