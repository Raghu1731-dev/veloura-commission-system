# Veloura — Commission Intelligence

A responsive, frontend-only insurance agent commission management dashboard built with HTML, CSS and vanilla JavaScript.

## Run locally
1. Extract the ZIP file.
2. Open the `commissionpro` folder in VS Code.
3. Open `index.html` in a browser, or use the VS Code Live Server extension.

No build step or database is required.

## Features
- Dashboard metrics, commission chart and agent tier distribution
- Agent management: add, edit, delete, search and filter
- Tier-based commission structure (Platinum 30%, Gold 25%, Silver 20%, Bronze 15%, Starter 10%)
- Commission calculator with optional tier bonus
- Save calculations to history and automatically create pending payout entries
- Payout processing, status filters and bulk processing
- Agent leaderboard and performance progress indicators
- Commission, agent and payout CSV exports
- Responsive mobile navigation and dark mode
- Browser localStorage persistence

## Design
A distinctive plum-purple and burgundy palette with muted rose and antique-gold accents.

## Important project note
This is a demonstration frontend for an internship assignment. It uses sample data and browser localStorage only. It is not connected to a real insurer, bank, payment gateway, backend authentication service or production database. Do not enter real customer or financial information.

## Suggested demo login
The project opens directly into a simulated Admin workspace. No real login credentials or authentication backend are implemented because the assignment specifies a frontend-only project with no database.

## Project structure
- `index.html` — application layout and pages
- `style.css` — visual design and responsive styles
- `script.js` — sample data, calculations, CRUD, payout workflow, CSV exports and localStorage
