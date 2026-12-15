# Shopify catalog cleanup for agencies

The pilot turns one supplier CSV into a Shopify CSV of draft products, a log of approved edits, and a worksheet for rows that need a decision. This fictional catalog shows what a delivery looks like.

| Supplier record | Before | After | Why it matters to the store |
| --- | --- | --- | --- |
| 5 · Copper Clip | USD price `14.5` | `14.50`, with the edit logged | The amount stays the same and the agency can see exactly what changed. |
| 1 · Café Cup | SKU `00127` | `00127` in the draft CSV | Both leading zeros survive, so the store can match the item to the supplier’s catalog. |
| 21 · Sage Mat | USD price `1,250` | Held for a price decision | The separator could mean different amounts. The item stays out of the import until the agency confirms its price. |

**Pilot · $150.** One supplier CSV of up to 100 simple new product rows, one sellable item per row, one currency, and one revision. Delivery is due within two business days after both payment is received and the agency approves the column mapping.

**Request a free ten-row sample.** Please email [n.catalogcleanup@gmail.com](mailto:n.catalogcleanup@gmail.com?subject=Ten-row%20catalog%20sample) without attachments or product details. Before you share ten product-only rows and headers, we’ll agree on a transfer method limited to named recipients. I’ll identify who will handle the files, list the providers involved (including OpenAI if hosted Codex is used), and agree with you on when I’ll delete my copies.

I’ll use your data only for your job and keep your files and all generated outputs out of GitHub. I’ll return a draft CSV, a change log and a worksheet for held rows through the agreed channel. I work from the CSV. Your agency checks existing products, previews the file and imports only `accepted-products.csv`. I don’t need a Shopify login, collaborator invite or API key.

## Inspect the delivery

All 30 fictional records are accounted for: **20 draft products and 10 held rows**. The change log records two approved edits. Source record numbers start at 1 after the header. A quoted newline belongs to the same record.

| File | What to inspect |
| --- | --- |
| [Supplier input](samples/supplier.csv) | The original 30 records, including the three above. |
| [Draft products](samples/accepted-products.csv) | The 20 accepted products. Each has draft status and online store publication set to false. |
| [Change log](samples/changes.csv) | The original and replacement text for each edit, plus the reason. |
| [Rows for review](samples/exceptions.csv) | Each question shows the current value and has a blank **Your answer** cell. |

## What the client sees

The agency can send [numbered questions](samples/client-questions.txt) so the client can reply without opening a spreadsheet. For example, two products share an item code.

> These products share item code ST-126. One can keep it. What code should each use?
>
> 2. Linen Tape — \_\_\_\_
> 3. Pine Hook — \_\_\_\_

If the client replies with `3. ST-127`, the agency enters `ST-127` for Pine Hook in the worksheet. Linen Tape still needs confirmation. Match replies by product and question because the message groups related items and the worksheet follows supplier order.

The client can also review the [two edits](samples/client-changes.txt) and [20 draft products](samples/client-products.txt) in plain text. Only [the draft product CSV](samples/accepted-products.csv) goes into Shopify.

Automated checks reconciled this delivery against the fictional answer key. A preview in the target Shopify store is still outstanding.
