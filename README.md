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
3. Ask. Every write is a draft until you confirm it. Anything that leaves the
   company, an email, an e-invoice, a payment run, waits for a person's approval
   in Trivis.

Works in English and Estonian.

## What data it sends

What you ask, and the text of documents you attach, goes to Trivis under your
own account and nowhere else. A chat cannot hand files to Trivis, so the
purchase batch card has a drop zone for the original documents. See the
[privacy policy](https://trivis.ee/en/privacy) and the
[terms of service](https://trivis.ee/en/terms).

The server behind the connector and the cards it renders are not in this
repository.

## Support and licence

Support: [trivis.ee/contact](https://trivis.ee/contact). Licensed under the MIT
licence, see LICENSE. The Trivis name and logo are trademarks of Trivis OÜ and
are not covered by the licence.
