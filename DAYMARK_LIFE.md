# DAYMARK / LIFE — Personal Lifestyle OS (v2.1)

**Purpose:** A private, personal-use dashboard for managing everyday money, fitness, food, habits, savings and plans. DAYMARK is being developed for one person's daily use first—not as a public product or subscription service.

## Product direction

- Personal-first: prioritise the owner's real routines and useful daily workflows.
- Mobile-friendly: usable on a phone as well as a desktop browser.
- Private by design: no account, server, analytics integration, bank connection or cloud sync in this version.
- Portable data: export a JSON backup and import it on another browser/device.
- Practical over complex: avoid public-user features, payments, subscriptions and social features for now.

## Personal setup

- Display name: Deevyanshu
- Height: 177 cm
- Starting weight reference: 71.84 kg
- BMI reference: 22.9
- Body-fat estimate: 28.2% (consumer bioelectrical-impedance estimate; not a clinical measurement)
- Goal: muscle gain with gradual fat loss / body recomposition
- Diet: vegetarian; dairy allowed; no eggs
- Supplements: none currently
- Food: mostly home-cooked
- Additional food budget: ₹150–250/day
- Gym timing: evening
- Starting calorie estimate: around 2,300 kcal/day; adjust from observed trends rather than treating as a fixed prescription
- Protein target: 115–125 g/day

These are planning references, not medical measurements or a substitute for individual professional advice. Update them when circumstances change.

## Modules

1. **Overview** — monthly expenses, budget use, workout count, habit completion, weekly rhythm and recent spending.
2. **Expenses** — add, filter and delete transactions; category and payment method; CSV export.
3. **Budgets** — monthly spending limit and category breakdown.
4. **Fitness** — weekly training structure, workout log and personal fitness focus.
5. **Meals** — vegetarian meal rhythm and protein guidance.
6. **Habits** — daily checklist for water, protein, movement, sleep and expense logging.
7. **Income** — record stipend, salary, pocket money, gifts, refunds and other inflows.
8. **Savings goals** — create a target and manually add contributions.
9. **Lifestyle insights** — recorded income, expenses, net cash flow, savings rate and category spending.
10. **Calendar** — manually add personal, work/study, health and workout events.
11. **Preferences** — edit profile and budget; export, import or clear app data.

## Expense categories and payment methods

Categories: Food, Transport, Gym & Fitness, Shopping, Health, Education, Subscriptions, Personal care, Family, Entertainment and Other.

Payment methods: UPI, Cash, Card, Bank transfer and Other.

## Personal meal rhythm

| Time | Meal idea |
|---|---|
| 8:00 AM | Besan chillas, curd and fruit |
| 11:00 AM | Milk and roasted chana |
| 1:30 PM | Roti, dal, sabzi, curd and salad |
| 5:00 PM | Banana and water before gym |
| 7–8 PM | Evening gym |
| 8:30 PM | Soya chunks or paneer, roti/rice and vegetables |
| 10:00 PM | Optional milk |

Protein target: 115–125 g/day. Calories: start around 2,300/day as an estimate, then review after roughly two weeks using average weight, waist, energy, hunger and training performance. Actual nutrition varies with portions, ingredients and preparation.

## Weekly training structure

| Day | Session |
|---|---|
| Monday | Push — chest, shoulders, triceps |
| Tuesday | Pull — back, biceps |
| Wednesday | Legs + core |
| Thursday | Cardio + mobility |
| Friday | Upper body |
| Saturday | Lower body + abs |
| Sunday | Rest |

Progress gradually, prioritise technique and recovery, and stop if an exercise causes sharp pain. The split is a starting structure and can be adjusted to recovery and schedule.

## v2.1 update

- Reframed DAYMARK explicitly as a personal-use workspace rather than a future public product.
- Updated dashboard and privacy language to reflect the personal-first direction.
- Added **Import backup (.json)** alongside the existing full-data export.
- JSON backups now include app name, version and export timestamp metadata.
- Import checks that the file resembles a DAYMARK backup and asks for confirmation before replacing records.
- Existing modules and local browser storage remain in place.

## Data, privacy and backup behaviour

- App records are stored in browser `localStorage` on the current device/browser.
- No account, cloud sync, remote database, analytics service or bank connection is implemented.
- Export all data as JSON from Preferences. This includes expenses, workouts, budget, habits, profile, income, savings goals and calendar events.
- Importing a JSON backup replaces the current DAYMARK records in that browser. Export current data first if it may be needed.
- Expense CSV export is available separately.
- Clearing browser/site data may erase records. Keep backups somewhere safe.
- Savings-goal contributions are manually tracked and are not automatically recorded as expenses or bank movements.
- Calendar entries are manual and do not create phone calendar notifications.
- Do not store banking passwords, card PINs, OTPs or other sensitive credentials in the app.

## Files

- `index.html` — responsive app with embedded CSS and JavaScript.
- `DAYMARK_LIFE.md` — product brief, personal setup and feature documentation.
- `README.md` — quick start and operating notes.

## Run locally

Open `index.html` in a modern browser. No build tools, package installation or server are required for basic use.

## Not included yet

Cloud backup/sync, authentication, bank integrations, recurring transactions, transaction editing, automatic calendar integration/notifications, advanced charts and installable PWA support are not implemented. They should only be considered if they materially improve the personal workflow.

## Disclaimer

DAYMARK is a personal productivity prototype, not a bank-connected finance application, medical service or clinical fitness assessment. Fitness and nutrition figures are estimates and should be adapted to individual needs.
