# NoviqERP for Claude

Connect a NoviqERP company to Claude: read its books, and raise its documents.

```
/plugin install noviqerp --marketplace seimranali/noviqerp-claude-plugin
```

In the Claude app or on claude.ai, add it as a custom connector instead — Settings → Connectors →
Add custom connector, with your own NoviqERP origin:

```
https://erp.noviqtechnologies.net/mcp
```

Self-hosted? Use your own origin, `https://erp.yourcompany.com/mcp`. Claude cannot reach localhost
or a private network address.

## What it does

**Reads the accounts.** Account and customer ledgers, trial balance, balance sheet, income
statement, cash flow, and aged receivables and payables. Every figure is computed on the server
from posted journals, so it agrees with the ledger rather than estimating from documents.

**Raises documents.** Quotations, sales orders and sales invoices; purchase orders and purchase
invoices; payment and receipt vouchers.

| Tool | Access | What it does |
| --- | --- | --- |
| `noviq_report` | read | the reports above, plus banking |
| `noviq_dashboard` | read | headline figures for sales, purchase, finance, inventory, production, export or payroll |
| `noviq_find` | read | customers, vendors, items, accounts, tax rates, units and invoices, and the ids documents refer to them by |
| `noviq_create_sales_document` | write | quotation, sales order, sales invoice |
| `noviq_create_purchase_document` | write | purchase order, purchase invoice |
| `noviq_create_voucher` | write | payment to a vendor, receipt from a customer |

## What it will not do

Documents are created as **drafts** wherever the document type has a draft state. Claude can put a
quotation or an invoice in front of you; posting it to the ledger stays your decision, in NoviqERP.

Payments and receipts are the exception, and the plugin says so rather than hiding it: NoviqERP has
no draft voucher, so recording one moves money in the books immediately. Claude is instructed to
read the amount, date, party and account back to you and wait for a yes.

Nothing here edits, voids or deletes a record that already exists, changes a customer, adjusts
stock, or runs payroll.

## Access is granted by you, not by Claude

Sign-in is your own NoviqERP account, over OAuth with PKCE. There is no API key to paste and no
credential stored on Claude's side.

The sign-in page offers two levels, with read-only selected by default:

| Level | Allows |
| --- | --- |
| Read only | dashboards, reports, ledgers, and looking records up |
| Read and create | the above, and creating documents and vouchers |

Claude can ask for write access; it cannot grant itself any. Whatever you grant is still bounded by
your own role and module permissions in NoviqERP, so the connection can never do more than you
could. It is bound to the one company you choose at sign-in, and re-checked against your current
membership on every call — remove the member in NoviqERP and the connection stops working.

Connecting requires an owner or admin account. Customer and vendor portal logins are refused.

## What is sent where

Claude sends your requests to the NoviqERP server you name, and that server answers with your own
company's data. Nothing is sent to Noviq Technologies unless you are using a Noviq-hosted ERP, in
which case it is the same server that already holds your books.

See the [privacy policy](https://noviqtechnologies.net/privacy-policy).

## Support

[noviqtechnologies.net/contact](https://noviqtechnologies.net/contact) ·
[terms](https://noviqtechnologies.net/terms)

The plugin is generated from the NoviqERP source tree; the MCP server it talks to ships with
NoviqERP 0.5.18 and later.
