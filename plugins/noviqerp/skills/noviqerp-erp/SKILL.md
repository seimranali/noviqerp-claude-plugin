---
name: noviqerp-erp
description: Read accounts and raise documents in NoviqERP. Use for ledgers, trial balance, balance sheet, income statement, cash flow, aged receivables and payables, and for creating quotations, sales and purchase orders, invoices, payment and receipt vouchers.
---

# Working with a NoviqERP company

The connected company's books are the source of truth. Every figure these tools return is computed
from posted journals, so quote what comes back rather than recomputing it, and never fill a gap
with an estimate — in a set of accounts a plausible number is worse than a missing one.

## Finding things first

Documents refer to customers, vendors, items and accounts **by id**, never by name. Call
`noviq_find` before creating anything, and before `noviq_report` with `account_ledger` or
`party_ledger`. If a search returns more than one plausible match, ask which one rather than
picking the first.

## Reading

`noviq_report` answers the accounting questions:

| Ask | `type` |
| --- | --- |
| What does this account show? | `account_ledger` (with `account`) |
| What has this customer or vendor done with us? | `party_ledger` (with `party`, `partyType`) |
| Do the books balance? | `trial_balance` |
| What do we own and owe? | `balance_sheet` |
| Did we make money? | `income_statement` |
| Where did the cash go? | `cash_flow` |
| Who owes us, and how late? | `receivables` |
| Who do we owe? | `payables` |

`balance_sheet` and `trial_balance` are as at `to`. The rest cover `from`–`to`, which default to
the start of this year and today. `noviq_dashboard` is the quicker, shallower view of one area.

When a trial balance has a non-zero `difference`, say so plainly and do not explain it away — it
means something is wrong in the books, and it is the most useful thing on the page.

## Writing

Creating documents needs a connection the user granted write access to. If a write is refused for
scope, tell them to reconnect NoviqERP and choose the option that allows creating documents.

- `noviq_create_sales_document` — `quotation`, `sales_order`, `sales_invoice`
- `noviq_create_purchase_document` — `purchase_order`, `purchase_invoice`
- `noviq_create_voucher` — `payment` (to a vendor), `receipt` (from a customer)

Three rules hold for all of them:

1. **Leave documents as drafts.** They are created as drafts so a person can check them. Only pass
   a `status` of `posted`, `confirmed`, `issued` or `sent` when the user has asked for exactly
   that, and say what posting will do: an invoice posted writes to the ledger, and a purchase
   invoice posted also receives stock.
2. **Never invent a number.** The company's own series allocates it. Report the number that comes
   back.
3. **Vouchers have no draft.** A payment or receipt moves money in the books the moment it is
   recorded. Read the amount, date, party and account back to the user and get a yes before
   calling, and never record one to "test" anything.

Read back what was created — type, number, status and total — so the user can find it in NoviqERP.

## What this connection cannot do

It creates documents; it does not edit or delete them, void anything, change a customer, adjust
stock, or run payroll. Those stay in NoviqERP, with a person. If asked, say so rather than
approximating with a new document — a correcting document the user did not ask for is a mess
someone has to unpick.
