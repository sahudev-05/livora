# LIVORA — Product brief

## Product vision

LIVORA is a personal life ecosystem for managing the practical and reflective sides of everyday life. Its core promise is one calm, private place to understand how you spend, care for your body, build routines, plan ahead and reflect on what matters.

**Tagline:** Your Life, In One Place.

## Product areas

1. **Overview** — monthly spending, budget, workouts and habit progress.
2. **Money** — expenses, budgets, income, savings goals and insights.
3. **Wellbeing** — workout log, meal planning and habits.
4. **Planning** — calendar and personal events.
5. **Imports** — future unified import hub for orders, rides, invoices and receipts.
6. **Wisdom Within** — spiritual reflection companion, with Gita context, journal and prompts today; AI conversation is a later secure integration.

## Existing working implementation

The supplied `index.html` is a functioning single-page browser app. It uses localStorage, has JSON backup/restore and CSV expense export, and is responsive. The Wisdom Within section saves reflections locally and displays a Bhagavad Gita 2.47 verse, meaning and high-level narrative context. The app does not currently include a real AI chat API, cloud sync, official commerce/ride integrations, OCR pipeline or email OAuth.

## Import strategy

Support Zepto, Blinkit, Myntra, AJIO, Uber, Ola, Rapido and other services through a single reviewable import workflow, not separate fake integrations. Preferred sequence:

- User-selected PDF/image/CSV/JSON receipt or invoice upload.
- User-forwarded/order confirmation email import, with narrow permissions if OAuth is later added.
- Share Sheet / iOS Shortcut or Android share flow where technically supported.
- Official APIs only after confirming documentation, access and terms.
- Manual entry fallback.

Every imported record must be reviewed before saving unless a user explicitly enables trusted auto-import. Include source, order/ride ID, timestamp, line items where available, fees, discounts, final paid amount, payment method only when stated, parse confidence and duplicate detection. Never invent missing fields. Handle refunds and cancellations without double-counting.

## Privacy and technical constraints

- Local-first; no personal data committed to Git.
- No collection of platform passwords, OTPs, PINs, session cookies or full card numbers.
- No private endpoint scraping or prohibited browser automation.
- No paid service or recurring cost without explicit approval.
- Keep API keys on a secure server, never in frontend code.
- Keep local-only use available even if optional backend integrations are configured.
- Preserve and migrate existing `daymark-*` localStorage records safely.

## Brand direction

Deep forest green and warm gold, quiet premium visual language, modern and approachable. Keep Wisdom Within as the name of the spiritual companion inside LIVORA rather than renaming it.
