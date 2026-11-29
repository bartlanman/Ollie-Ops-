# Ollie Ops Agent — Basic City Beer Co.

Working knowledge base for an AI agent that audits, cleans up and automates the brewery's
[Ollie Ops](https://app.ollieops.com/3950107/dashboard) account.

## What's here

| Path | What it is |
|---|---|
| `reference/ollie_ops_reference.md` | How Ollie Ops works, paraphrased from all 88 articles in Ollie's help center: navigation, data model, workflows, QuickBooks posting behavior, dangerous actions, reports. Items marked **[inferred]** came from video-only articles and need checking in the app. |
| `walkthrough/ui_notes.md` | What the real screens look like, verified in the live account. Wins over the reference when they disagree. |
| `audits/2026-11-07_audit.md` | First full audit of the account, with findings and recommended cleanup order. |
| `audits/2026-11-27_cellar_capacity.md` | Cellar capacity from Ollie tanks and recipes: about 6,100 bbl/yr today (lagering in brites, spill to fermenters); what Stage 2 must add for the recap plan |
| `processes/taproom-pull-procedure.md` | **The taproom pull procedure** (ask for it by that name): step by step for the $0 Ollie invoice + QuickBooks Taproom - Internal invoice, the automatic close-out, weekly and month-end checks (production walk-in count), fixing mistakes. Showroom is Ollie-only (counts via Toast). |
| `processes/finished-goods-and-taproom-transfers.md` | How finished goods are created (packaging) and depleted ($0 Sales invoices), the taproom transfer routine, and the QuickBooks connection plan. |

## Ground rules for the agent
1. Read-only by default. Any change in Ollie needs Bart's explicit OK first.
2. Ollie → QuickBooks sync is one-way. Deleting/unreceiving/dumping in Ollie rewrites QBO entries.
3. No accounting-affecting change while QuickBooks is disconnected.
4. Prefer fixing data at the source (brew log, PO, recipe) over adjustments.
5. Record every change made, and why, in a dated log under `changes/`.

## Cellar — settled, do not ask again (Bart, 2026-11-27)
Lagers lager about two weeks in the **brites**; they can stay in the fermenter when the brites are full.

## Status (2026-11-18)
- QuickBooks stays **disconnected on purpose** until the inventory cleanup is done (Bart, 2026-11-18). Don't reconnect.
- Taproom keg pulls: $0 Sales invoice to the existing customer **Taproom Sales/Transfer**; the QuickBooks side runs on its own (see `processes/`).
- Ollie Order is not owned and not needed.

## Status (2026-11-07)
- Audit complete; QuickBooks disconnected — waiting on reconnect before cleanup.
- UI walkthrough partly done (tank menu, Update Volume, Transfer, Packaging).

## RVA Basic City — settled, do not ask again (Bart, 2026-11-18)
RVA Basic City / Bask RVA LLC is a **franchise**. Basic City sells it beer and collects royalties. Beer goes **Basic City -> Zymurgy Synergy -> Bask RVA / RVA Basic City**, and **Zymurgy Synergy pays Basic City** for the beer. QBO: beer invoiced to customer **Zymurgy Synergy-PO (729)**; royalties invoiced to **Bask RVA LLC**. Ollie: the same beer is logged to customer **RVA Basic City**. Real third-party sales, never internal transfers, not taproom volume. Zymurgy Synergy LLC has its own QBO (realm 9130351439209336); 2026 invoice-by-invoice match: `audits/rva-zymurgy-match-2026.md`.

## QuickBooks changes log
- `reference/qbo-changes-2026-11-18.md`: everything changed in QuickBooks on 2026-11-18 (taproom back-fill JEs, Victory Amex recode, double-booking cleanups, setup).
