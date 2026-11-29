# Taproom Keg & Case Pulls — Ollie + QuickBooks Procedure

Updated 2026-11-28 (Bart). Live, editable copy: [Claude Doc](https://claude.ai/artifact/Lac89DJmLFetW8V9y9dZtw). If the two disagree, the Claude Doc is newer — update this file to match.

Ask for it as: **"the taproom pull procedure"** / **"Ollie invoicing procedure"**.

## What this covers

Every keg or case that leaves the **brewery walk-in** for the Taproom gets logged twice:

1. **Ollie Ops — a $0 Sales invoice** to *Taproom Sales/Transfer*. This is what takes the beer out of inventory.
2. **QuickBooks — an invoice** to *Taproom - Internal* at wholesale. This books the brewery's internal sale and the taproom's beer cost. It does **not** touch inventory.

The daily 6:47am scheduled task closes out the QuickBooks invoice automatically. Nobody pays anything and no cash moves.

> **Important — where inventory comes off.** The QuickBooks invoice does not draw down inventory. All beer items in QuickBooks are non-inventory items (quantity tracking off), the same as the distributor invoices. Ollie is the inventory system: the $0 Ollie invoice is what removes the kegs/cases from Finished Goods. Once Ollie is reconnected to QuickBooks (planned after the Nov 30 close), that same Ollie invoice will post the real cost of the beer to QuickBooks (Finished Goods → COGS). Until then, QuickBooks inventory is set by the month-end true-up entry.

## The model in one picture

| Step | System | Who | What it does to the books |
| --- | --- | --- | --- |
| Packaging run | Ollie | Brewery crew | Beer goes **into** the walk-in (Finished Goods) |
| $0 invoice to Taproom Sales/Transfer, marked shipped | Ollie | Whoever pulls the beer | Beer comes **out** of the walk-in. After reconnect: Dr COGS / Cr Finished Goods at Ollie cost |
| Invoice to Taproom - Internal at wholesale | QuickBooks | Whoever logs the pull (owner still to be named) | Brewery shows wholesale income |
| Close-out (reclass JE, bill, payment, bill payment) | QuickBooks | **Automatic**, 6:47am daily | Income moved to 4700000, taproom cost to 5700000, both legs settled through the $0 clearing account |
| Month-end walk-in count | Ollie | Production | Production counts the brewery walk-in on the last day of the month; differences vs Ollie Finished Goods go in as an Ollie adjustment |

## Part 1 — Ollie: log the pull ($0 invoice)

Do this the same day the beer leaves the brewery walk-in.

1. Go to **Sales** (`app.ollieops.com/3950107/invoices`) → **New invoice**.
2. **Customer:** *Taproom Sales/Transfer*. (Foundry pulls → *Foundry Sales/Transfer*; Showroom → *Showroom Sales/Transfer*.)
3. **Invoice date:** the day the beer left the walk-in.
4. Add one line per product and package: pick the product, the variant (1/2 bbl, 1/6 bbl, 12oz case, 16oz case), the quantity, and the **lot** if Ollie asks.
5. **Price: leave every line at $0.00.** All Ollie default prices are $0. If a price shows up, someone typed it — set it back to $0. Billing never happens in Ollie.
6. Save.
7. From the Sales list, row actions → **Mark as shipped** → ship date = the invoice date → **Mark shipped**.

**Never click** in Ollie for these invoices: *Post to Accounting*, *Mark as paid*, or *Cancel*. Those are live actions (Post to Accounting is on hold until Ollie support answers how $0 invoices post to QuickBooks).

**Bask-It variety packs:** if variety packs go to the taproom, record an Ollie **repackaging run** when the packs are built, so the Crispy Bask, Baby Bask, Bask and Golden Child 12oz singles come out of inventory.

## Part 2 — QuickBooks: invoice the taproom at wholesale

Do this the same day, from the Ollie invoice you just made.

1. **+ New → Invoice.**
2. **Customer:** *Taproom - Internal*.
3. **Invoice date:** same as the Ollie invoice date.
4. **Location:** DISTRIBUTION.
5. Add one line per product/package, using the regular keg or can **items** (the same ones used on distributor invoices). **Quantities must match the Ollie invoice exactly.** The rate fills in from the item's list price — that is the wholesale price; don't change it.
6. **Tax:** NON. **No keg deposit lines** and no account (non-item) lines — the close-out task skips any invoice that has them.
7. **Memo / message:** `Ollie #<invoice number>` so the two can be matched.
8. **Save and close.** Do not receive a payment — leave it open.

That's it. Do not create a bill, payment or journal entry by hand.

## Part 3 — What happens automatically (6:47am daily)

The scheduled task *Daily taproom keg transfer close-out* finds every open *Taproom - Internal* invoice and, dated the invoice date, posts four entries (memo `Internal transfer - Inv <#>`):

| # | Entry | Effect |
| --- | --- | --- |
| a | Journal entry (location DISTRIBUTION) | Dr the keg/can income accounts (137 / 139 / 1), Cr **4700000 Internal Beer Sales - Transfers** |
| b | Bill from *Basic City Brewing - Internal* (location TAPROOM) | Dr **5700000 COGS - Internal Beer Purchases** |
| c | Payment on the invoice | Deposited to **1001020 Inter-Department Clearing** |
| d | Bill payment on the bill | Paid from 1001020 — clearing nets back to **$0.00** |

Result: production shows wholesale income, the taproom shows the same amount as beer cost, and company-wide the two cancel. You get a push message only if something was processed, skipped or is off.

**It skips (and flags) an invoice if:** it's dated in a closed period, has a keg deposit or account line, uses an item that doesn't post to 137/139/1, or was already partly processed.

## Part 4 — Weekly and month-end checks

**Monday 7:13am — Weekly walk-in & transfer check** (automatic, read-only). It flags:

- any Ollie invoice with a price on it
- Ollie invoices more than 2 days old not marked shipped
- Ollie taproom pulls with no matching QuickBooks Taproom - Internal invoice (and the reverse)
- distributor deliveries that differ between Ollie and QuickBooks
- missing Bask-It repackaging runs, weeks with no taproom pull, or oversized "bunched up" pulls
- clearing account not at $0

It ends with a walk-in count sheet ("Ollie says / Counted ___").

**Month-end (last day of the month):**

- [ ] Every pull for the month is in Ollie **and** QuickBooks by end of the last day (the month locks on the 1st).
- [ ] 1001020 Inter-Department Clearing = **$0.00**.
- [ ] No open invoices for Taproom - Internal; no open bills from Basic City Brewing - Internal.
- [ ] 4700000 = 5700000 for the month.
- [ ] Ollie Taproom Sales/Transfer quantities = QuickBooks Taproom - Internal quantities.
- [ ] Production counts the brewery walk-in (use the Monday count sheet: "Ollie says / Counted ___") and compares it to Ollie Finished Goods. Differences go in as an Ollie inventory adjustment dated the last day of the month, after Bart OKs them.

## Fixing mistakes

| Problem | Fix |
| --- | --- |
| Wrong quantity on the **Ollie** invoice | Edit the invoice line (status stays shipped). Then fix the QuickBooks invoice to match. |
| Wrong quantity on the **QuickBooks** invoice, **before** 6:47am next day | Edit the invoice normally. |
| Wrong quantity on the QuickBooks invoice **after** it was closed out | Don't edit or void it. Tell Bart — the JE, bill and both payments must be corrected together. |
| Price typed into Ollie | Set the line back to $0.00 and save. |
| Forgot the QuickBooks invoice | Make it now, dated the day the beer left. Monday's check catches any you miss. |
| Beer went to Foundry or Showroom | Ollie only (Foundry / Showroom Sales/Transfer). No QuickBooks internal invoice. Showroom beer is managed through Toast counts; Foundry's QuickBooks setup is still open. |

## Quick reference — IDs

| Thing | QuickBooks ID |
| --- | --- |
| Customer Taproom - Internal | 1670 |
| Vendor Basic City Brewing - Internal | 1671 |
| 4700000 Internal Beer Sales - Transfers | 1150040076 |
| 5700000 COGS - Internal Beer Purchases | 1150040077 |
| 1001020 Inter-Department Clearing (must be $0) | 458 |
| 1302100 Taproom Beer Inventory | 459 |
| Locations | DISTRIBUTION = 2, TAPROOM = 5 |

## Still open

- **Who owns the QuickBooks invoice.** November slipped because nobody was making them; the warehouse logged Ollie only. Recommend: whoever logs the Ollie pull also makes the QuickBooks invoice, same day.
- **Foundry** has no QuickBooks internal customer or close-out yet. Showroom won't get one: it's logged in Ollie only, and its counts are managed through Toast.
- **Ollie → QuickBooks reconnect** (after Nov 30 close). Until Ollie support confirms how $0 Sales invoices post, nobody clicks *Post to Accounting*.
