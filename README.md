# MyCredit Gadget Finance

Finances smartphones through daily or weekly M-PESA instalments: customers, dealers and stock, a seven-step sale, loans, payments, double-entry books, arrears, device locks, commissions and reports.

## What works, and what is waiting

| Area | State |
| --- | --- |
| Sign-in, two-step sign-in, roles, approvals, audit trail | Working |
| Customers, consents, encrypted documents, dealers, stock, transfers, counts | Working |
| Sale from application to activation, with printed agreement | Working. The agreement wording is a draft for Legal |
| Loans, schedules, arrears, early settlement, restructure, write-off | Working. Finance must confirm the rules in `docs/FINANCIAL_RULES.md` |
| Ledger, trial balance, profit and loss, reconciliation | Working |
| M-PESA by Paybill, verified by importing Safaricom's statement | Working with a sample file. Try it with a real statement first |
| M-PESA prompts, live notifications, automatic status checks | Written to the documentation. **Not yet run against Safaricom**; needs credentials |
| SMS through Africa's Talking | Written. **Not yet run against the provider**; needs credentials |
| Device locks | Working as a staff task: carried out in the provider's portal, recorded here with its reference. No provider is connected directly |
| Credit bureau and ID registry | Checks are done outside and their references recorded |
| Scoring engine, USSD, WhatsApp, automatic payouts | Not built |

## See the demonstration

Needs a computer with Docker. Everything in it is fictional.

```
cp .env.example .env
```

In `.env` set `APP_ENV=demo`, `SITE_HOST=localhost`, `SITE_URL=https://localhost`, `ALLOWED_HOSTS=localhost,web`, `MPESA_SHORTCODE=600000`, and a different `openssl rand -hex 32` value for each blank key and password in the second block. Then:

```
docker compose up -d --build
docker compose exec web python manage.py seed_demo
```

Open https://localhost, accept the local certificate and press **Open the demonstration**. The yellow bar switches between roles. The switcher does not exist in test or production.

## Where things are

| Folder | Holds |
| --- | --- |
| `core` | Users, the permission matrix (`perms.py`), approvals, audit, background jobs |
| `dealers` | Dealers, stores, phones, stock movements |
| `lending` | Customers, products, the sale (`sales.py`), loan arithmetic (`calc.py`), servicing |
| `money` | Ledger, M-PESA, payments, reconciliation |
| `ops` | Device locks, commissions, messages, the daily run |
| `guard` | Database rules: who sees which rows, permanent records, balanced entries |
| `web` | Pages, forms, reports, PDFs |
| `tests` | 79 automated tests |

## Guides

- `docs/GO_LIVE.md`: everything needed before the first real customer
- `docs/OPERATIONS.md`: installing, updating, backing up, recovering
- `docs/FINANCIAL_RULES.md`: every rule, with its choice and example
- `docs/PERMISSIONS.md`: who can do what
- `docs/STAFF_GUIDE.md`: daily work for each role

## Run the tests

Needs Python 3.13 and PostgreSQL 16 with an ordinary account that can create databases.

```
pip install -r requirements.txt
APP_ENV=test SECRET_KEY=x DATA_KEY=y DB_USER=... DB_PASSWORD=... python manage.py test tests
```
