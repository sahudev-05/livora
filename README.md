# LIVORA

**Your life, in one place.**

LIVORA is a local-first personal life workspace that brings everyday money management, wellbeing, routines, planning and inner growth into one responsive app.

## Included in this starter

- Expense tracking, category breakdowns and monthly budget
- Income tracking, savings goals and cash-flow insights
- Workout logging, meal planning and daily habit checklist
- Personal calendar/events
- JSON backup/restore and CSV expense export
- **Wisdom Within** reflection space with a Bhagavad Gita 2.47 passage, context, daily reflection prompts and private journal entries
- LIVORA logo and brand assets

## Run locally

No build tools or package installation are required for the current single-page app.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. For a local server, run `python -m http.server 8000` in the project directory and visit `http://localhost:8000`.

The app stores information in browser `localStorage` on the current device/browser. It does not automatically sync across devices. Use **Preferences → Export backup** regularly. Existing v2.1 browser data continues to use its legacy `daymark-*` storage keys so an existing local installation is not silently abandoned by the rebrand.

## Privacy and public repository warning

The repository is intended to be public, but **never commit personal records, exported backups, receipt files, `.env` files, API keys, OAuth tokens, passwords or private chatbot conversations**. `.gitignore` excludes common local data and secret files. The app's locally stored records are not published by pushing this source repository.

## Integrations: honest current status

LIVORA currently has working local modules and a local Wisdom Within reflection experience. It does **not** claim to be connected to Zepto, Blinkit, Myntra, AJIO, Uber, Ola, Rapido, Gmail or an AI provider. Those services do not offer one universal, free, public personal-data API. The next integration work should use user-approved receipt/file imports, compliant share workflows and official APIs only where genuinely available. Do not scrape private endpoints or collect platform passwords/OTP/session cookies.

An actual generative spiritual chatbot requires a secure backend and a configured AI provider. Never put an AI secret in browser JavaScript or a public GitHub repository. See `CLAUDE_MASTER_PROMPT.md` for the remaining implementation brief.

## Brand

- Product: **LIVORA**
- Tagline: **Your Life, In One Place.**
- Companion experience: **Wisdom Within**
- Repository suggestion: `https://github.com/sahudev-05/livora`

## Files

- `index.html` — working app
- `livora-logo.png` — brand logo
- `LIVORA_PRODUCT_BRIEF.md` — product scope and current status
- `CLAUDE_MASTER_PROMPT.md` — focused continuation brief for Claude
- `CHANGELOG.md` — changes
