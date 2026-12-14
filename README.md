# Trivis for Claude

Trivis is bookkeeping for Estonian companies. This plugin connects Claude to one
of your Trivis companies and teaches it how to work there: sales invoices drafted
from plain language and reviewed in a card inside the conversation, supplier
invoices read and checked before anyone posts them, and questions about
receivables, payables, cash flow and the ledger answered from the books.

## How to use it

1. Add Trivis from the Claude directory.
2. Connect Trivis when Claude asks. You sign in with your Trivis account and
   choose the company. The connection is bound to that company and to the
   access level of your role there.
3. Ask. Invoices start as drafts and are posted when you ask for it.

Works in English and Estonian.

## What it can change in your company

Through the Trivis connector Claude can:

- create, edit and delete draft invoices and their rows;
- post invoices and journal entries to the ledger, and cancel or credit posted
  invoices;
- create and update contacts, tasks, deals and notes, which are saved at once,
  not as drafts;
- record payments and match bank statement rows in the books, generate a VAT
  report and mark it as filed in Trivis;
- send a posted invoice to its customer by email or as an e-invoice;
- publish an invoice's public page, which anyone who has it can open to view
  and pay the invoice.

It cannot move money, file anything with the tax authority, or change who has
access to the company.

Sending an invoice by email or e-invoice through Claude is off for a company
until one of its admins switches it on in Trivis under Members, Kept for
people. When you connect you choose Read only or Read & Write; with Read only
nothing in the list above is offered.

## What data it sends

What you ask, and the text of documents you attach, goes to Trivis under your
own account. Trivis passes on only what you ask it to: an invoice you send goes
to its customer by email or through the e-invoice network, and looking up an
Estonian company asks the business register. A chat cannot hand files to
Trivis, so the purchase batch card has a drop zone for the original documents.
See the
[privacy policy](https://trivis.ee/en/privacy) and the
[terms of service](https://trivis.ee/en/terms).

The server behind the connector and the cards it renders are not in this
repository.

## Support and licence

Support: [trivis.ee/contact](https://trivis.ee/contact). Licensed under the MIT
licence, see LICENSE. The Trivis name and logo are trademarks of Trivis OÜ and
are not covered by the licence.
