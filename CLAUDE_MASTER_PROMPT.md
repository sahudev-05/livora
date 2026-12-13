# CLAUDE MASTER PROMPT — LIVORA

You are continuing an existing working project, not starting from scratch. The product is **LIVORA — Your Life, In One Place**. Its spiritual companion is **Wisdom Within**. The owner wants as much real implementation completed in this repository as is safe and practical, so leave only work that genuinely requires credentials, platform approvals, external accounts or user decisions.

## 1. Start with the repository, not assumptions

Read `README.md`, `LIVORA_PRODUCT_BRIEF.md`, `CHANGELOG.md` and inspect all source files. `index.html` is the existing app and must remain functional. First create a concise feature/status matrix. Do not claim features exist unless you verify them in code and test them.

## 2. Product direction

LIVORA combines:
- Personal finance: expenses, budgets, income, savings goals, cash-flow and insights.
- Wellbeing: workouts, meals and habits.
- Planning: calendar and routines.
- Shopping/transport: order and ride tracking/imports from Zepto, Blinkit, Myntra, AJIO, Uber, Ola, Rapido and other everyday services.
- Spirituality: Wisdom Within, a Bhagavad Gita-informed reflective companion that offers verse, meaning, original context, empathetic support and practical next steps without claiming religious authority.

Keep the product cohesive. Do not create a disconnected set of generic dashboards.

## 3. What is already implemented

The current single-page browser app includes local expense tracking, budget, income, savings goals, insights, workout log, meal planning, habits, calendar, local JSON backup/restore and CSV expense export. It has a Wisdom Within page with a Bhagavad Gita 2.47 verse, translation/meaning, concise Kurukshetra context, reflection prompts and a locally saved journal. A LIVORA logo asset is included.

Verify these features before changing them. Keep all existing functionality and preserve old user data. Existing data currently uses `daymark-*` localStorage keys for backward compatibility; do not casually rename or clear them. Add safe versioned migrations if needed.

## 4. Finish the real work in this order

### A. Stabilise and polish the existing app
- Test every form, navigation item, delete action, filter, export and restore path.
- Fix real bugs, validation, escaping, accessibility, mobile layout and empty/error states.
- Ensure backups include every data type, including Wisdom Within reflections and future imports.
- Add backup schema versioning and a safe migration path.
- Improve branding consistently to LIVORA, including page title, visible copy, filenames, documentation and metadata. Remove accidental DAYMARK user-facing labels while retaining legacy storage keys only where needed for migration.
- Add a useful logo favicon/app icon if feasible; do not distort the supplied logo.

### B. Build a unified Imports feature
Create a usable Imports screen and a common transaction model for purchases and rides. Support:
- Manual order/ride entry.
- CSV and JSON import with column mapping/validation where feasible.
- PDF and image receipt upload with local parsing/OCR only if a free, browser-compatible, maintained library can be added with an appropriate licence and acceptable bundle size. If OCR is uncertain, show a review screen and require confirmation.
- Duplicate warnings using source + order/ride ID, with cautious date/amount matching only as a secondary signal.
- Refunds, cancellations and adjustments without double-counting.
- Import source, confidence, review state and original file reference.
- Imported transactions flow into the existing expense ledger, monthly insights and backup/export.

Use integer paise or decimal-safe arithmetic for money. Never guess unknown payment methods, item details or amounts. Make manual entry reliable even when no integration exists.

### C. Platform support — honest, compliant and free-first
Investigate Zepto, Blinkit, Myntra, AJIO, Uber, Ola and Rapido individually. Do not claim public APIs exist without official documentation and verified access. Do not scrape logged-in websites, call reverse-engineered private endpoints, harvest cookies, automate OTP/login, or ask the user to store service passwords.

Implement supported universal paths first: upload invoice/receipt, import user-exported CSV/JSON, user-forwarded email file, and share-in workflow where technically feasible. Document iOS Safari limitations and offer iOS Shortcuts/share instructions. Android notification access must be optional and must not be presented as cross-platform. If an official API requires partner approval, mark it as unavailable pending approval rather than simulating a connection.

### D. Wisdom Within — complete the integration boundary
Keep Wisdom Within as a first-class LIVORA area. Improve the reflective experience and add a conversation UI only if it can be connected safely. A true generative chatbot requires a backend proxy and a configured provider/API key. Never put secrets in `index.html`, client bundles, GitHub Actions logs or a public repository. Provide:
- A provider-agnostic server endpoint interface and `.env.example` with placeholder names only, if a backend is justified.
- Server-side validation, rate limiting, safe error handling and no logging of private journal/chat content by default.
- A clear offline fallback and a clear “AI not configured” state.
- A structured response format: empathetic acknowledgement, relevant Gita verse(s) with accurate source/reference and context, plain-language meaning, practical next step, gentle reflection question.
- Do not invent Sanskrit verses, references, translations or historical context. Cite chapter/verse. Avoid presenting spiritual content as medical, legal or crisis care. For imminent danger/self-harm, prioritise appropriate emergency support.

If the owner has a separate Wisdom Within project, do not assume it is available in this repository. Build a clean integration point and explain exactly what URL, source folder or credentials are still required. Do not iframe an unknown/private URL.

### E. PWA and deployment readiness
Make the app installable/offline only if this can be tested without risking local data. Add manifest, service worker and icons as appropriate. Explain GitHub Pages limitations: browser localStorage does not sync across devices, and static hosting cannot safely hold AI/API secrets. Keep local-only mode fully functional.

## 5. Security and public GitHub requirements

The target repository is public: `https://github.com/sahudev-05/livora`.
- Never commit real expense data, backups, receipts, journal entries, chat histories, tokens, passwords, API keys or `.env` files.
- Keep `.gitignore` robust and add `.env.example` only with fake placeholders.
- No paid APIs, paid OCR or subscriptions without explicit approval.
- Do not collect bank credentials, UPI PINs, card PINs, OTPs, platform passwords, session cookies or full card numbers.
- Keep local data on device by default; describe any data leaving the device before enabling it.

## 6. Engineering rules

- Prefer small, tested changes over a risky framework rewrite.
- Do not add dependencies without a clear need, licence review and maintenance check.
- Use semantic HTML, accessible labels, keyboard navigation and responsive layouts.
- Escape user-generated text before inserting it into HTML; avoid unsafe `innerHTML` for untrusted content.
- Validate imported files, size and type. Never execute imported content.
- Keep a clear separation between implemented, experimental and unavailable integrations.
- Do not add fake buttons or demo-only “connected” states.
- Run available syntax checks and tests. If browser testing is unavailable, state that honestly.

## 7. Deliverables expected

Do the implementation, not just another plan. At the end provide:
1. Complete updated project files, not isolated snippets.
2. Updated README, product brief and changelog.
3. Tests actually run and their results.
4. Exact remaining blockers that require the owner (API keys, approved access, sample invoices, Wisdom Within source/URL, hosting decisions).
5. Exact CMD commands to commit and push to the public `livora` repository.

Do not ask the owner to repeat their GitHub username, local project path or repo choice. Known details:
- GitHub username: `sahudev-05`
- Target repo: `https://github.com/sahudev-05/livora.git` (public)
- Existing local folder on owner's Windows PC: `D:\Downloads\DAYMARK_GitHub_Starter_v2_1\DAYMARK_GitHub_Starter`

## 8. First action

Inspect and test this repository. Then implement the remaining safe, credential-free work directly. Do not stop after producing a roadmap. Ask a question only when a decision or credential is truly required to proceed.
