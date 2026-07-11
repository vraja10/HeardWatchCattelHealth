# 🐄 Herdwatch — Cattle Health Monitoring Dashboard

A simple, self-contained dashboard for tracking the health of a cattle farm herd: animal records, vaccination schedules, veterinary visits, and health trend charts — all in one place.

Built with **plain HTML, CSS, and JavaScript** (no build step, no framework required) plus **Chart.js** for graphs and a **SQL schema** for real database storage. Runs directly in the browser with bundled sample data, or wire it up to your own backend/database when you're ready.

![status](https://img.shields.io/badge/status-active-brightgreen) ![license](https://img.shields.io/badge/license-MIT-blue)

---

## Features

- **Overview dashboard** — herd size, % healthy, active cases, vaccinations due, plus charts for weight trends, herd status breakdown, and vaccination coverage
- **Cattle Registry** — searchable, filterable table of every animal with ID, breed, sex, age, weight, status, and pen location
- **Vaccinations** — full vaccination history with due-date tracking (up to date / due soon / overdue)
- **Veterinary Visits** — diagnosis, treatment, and follow-up log per visit
- **Health Trends** — per-animal temperature and weight charts over time
- **Animal detail drawer** — click any row anywhere in the app to see a full profile: vaccination history, vet visits, and recent health checks for that animal
- **Ear-tag style ID badges** — color-coded by health status at a glance

## Screenshots

> Add your own screenshots to `/screenshots` after running the app locally, e.g. `screenshots/overview.png`, `screenshots/registry.png`.

## Tech Stack

| Layer      | Tool |
|------------|------|
| Structure  | HTML5 |
| Styling    | CSS3 (custom properties, no framework) |
| Logic      | Vanilla JavaScript (ES6+) |
| Charts     | [Chart.js](https://www.chartjs.org/) (via CDN) |
| Fonts      | Zilla Slab, Inter, IBM Plex Mono (Google Fonts) |
| Data       | Bundled JS sample data by default; SQL schema included for a real database |

No `npm install`, no bundler, no server required to run the demo — it's static files.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/herdwatch-cattle-dashboard.git
cd herdwatch-cattle-dashboard
```

### 2. Run it

Because the app uses `fetch`-free, script-tag-based JS, you can just open `index.html` directly in a browser — **or** serve it locally (recommended, avoids any browser file:// quirks):

```bash
# Python
python3 -m http.server 8000

# or Node
npx serve .
```

Then open **http://localhost:8000** in your browser.

### 3. (Optional) Connect a real database

The dashboard ships with sample data in `js/data.js` so it works out of the box. To back it with a real database:

1. Create the database using `sql/schema.sql`
2. Seed it (optionally) with `sql/sample_data.sql`
3. Build a small API (Node/Express, Flask, PHP, etc.) that returns JSON in the same shape as the arrays in `js/data.js` (`CATTLE`, `VACCINATIONS`, `VET_VISITS`, `HEALTH_RECORDS`)
4. Replace the `<script src="js/data.js">` include with a `fetch()` call to your API in `js/app.js`

## Project Structure

```
cattle-health-dashboard/
├── index.html              # App shell: sidebar nav + all views
├── css/
│   └── style.css           # Design system + component styles
├── js/
│   ├── data.js              # Sample dataset (cattle, vaccinations, vet visits, health records)
│   ├── charts.js            # Chart.js chart configurations
│   └── app.js                # Navigation, rendering, filters, detail drawer
├── sql/
│   ├── schema.sql            # Database schema (cattle, vaccinations, vet_visits, health_records)
│   └── sample_data.sql       # Seed data matching js/data.js
├── screenshots/              # (add your own screenshots here)
└── README.md
```

## Data Model

| Table            | Purpose |
|-------------------|---------|
| `cattle`          | Core animal registry — ID, breed, sex, birth date, weight, status, pen location |
| `vaccinations`     | Vaccine name, date given, next due date, administering vet |
| `vet_visits`       | Reason for visit, diagnosis, treatment, follow-up date |
| `health_records`   | Periodic checks — temperature, weight, heart rate |

See `sql/schema.sql` for full column definitions, constraints, and indexes.

## Customizing

- **Colors & type** — all design tokens live at the top of `css/style.css` under `:root`
- **Add an animal** — add an object to the `CATTLE` array in `js/data.js` (or insert a row via `sql/schema.sql` if using a real DB)
- **Add a vaccine/visit/record** — same pattern, in the corresponding array

## Roadmap Ideas

- [ ] Authentication for multi-user farm teams
- [ ] CSV export of registry / vaccination data
- [ ] Photo upload per animal
- [ ] Email/SMS reminders for upcoming vaccinations
- [ ] Breeding & calving records module

## License

MIT — free to use, modify, and adapt for your own farm.
