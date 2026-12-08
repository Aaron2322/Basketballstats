# HoopMap – Basketball Shot Map & Stats Tracker

A free, no-account basketball analytics site. Click a half-court to log shots, get live player and team stats, and share a read-only link. Plain HTML/CSS/JavaScript in a single `index.html` – no build step, no server, no paid services.

## Features
- Multiple teams, rosters (add / rename / change jersey number / remove), separate stats per team
- Multiple games, resume unfinished games, **Done** button, completed games stay viewable
- Click-to-record shot map: player, 2PT / 3PT / **Layup** (its own type), made/missed, contested, fadeaway
- Click a shot to edit or delete it; everything updates instantly
- Scoring: made 2PT = 2, made 3PT = 3, made layup = 2, miss = 0. Each shot has exactly one type, so layups are never double-counted
- Overall tab: filter by team, player, single game, completed games or all games; combined shot map; player comparison and team tables
- Hover (or tap on phones) any shot for player, jersey, type, result, contested, fadeaway, points
- Share button creates a link containing all data (compressed into the URL). Opening it shows a read-only snapshot with an option to save a copy. Invalid links show an error and fall back to your saved data
- Data saved in the browser (`localStorage`); light/dark theme; responsive layout

## Deploy to GitHub Pages
1. Create a new GitHub repository named `basketball-stats` (public).
2. Upload `index.html` and `README.md` (or `git init`, `git add .`, `git commit -m "HoopMap"`, `git remote add origin <your repo URL>`, `git push -u origin main`).
3. In the repo go to **Settings → Pages**, set **Source** to *Deploy from a branch*, branch `main`, folder `/ (root)`, and save.
4. After a minute the site is live at `https://<your-username>.github.io/basketball-stats/`.

To run locally, just open `index.html` in a browser.

## Notes
- Data lives in each browser. Clearing site data erases it – use Share to keep a copy.
- Share links hold the whole dataset, so very large datasets make long URLs; some chat apps may truncate those.
- Shots are positioned on the court by click; 2PT/3PT is the type you select, not auto-detected from the line.
