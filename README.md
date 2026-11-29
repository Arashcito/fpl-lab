# FPL Lab

**Your team, your move.** Enter your Fantasy Premier League team ID (or paste the link to your FPL Points page) and FPL Lab tells you which transfers to make, who to captain and why, based on expected points for the next few gameweeks.

**Live:** https://fpl-lab-atan.onrender.com (free hosting: the first visit after a quiet spell takes about a minute to wake up)

![My Team: squad scoreboard, transfer advice, captain picks and the XI on a pitch](docs/images/my-team.png)

![Top Picks: expected points per gameweek, with the breakdown for one player](docs/images/top-picks.png)

## Features

- **My Team:** loads your squad, bank and free transfers, then recommends 0, 1 or 2 transfers (within budget, max 3 per club, counting −4 hits). Each suggestion comes with its reasons.
- **Captain picks:** your XI ranked by expected points for the next gameweek.
- **Team sheet:** your starting XI in formation on a pitch, with the bench. Each shirt shows the player's expected points; suggested transfers out and injury doubts are flagged.
- **Fixture heatmap:** expected points for every squad player in each of the next 1–6 gameweeks.
- **Top Picks:** the best players by expected points, filterable by position and price.
- **Accuracy:** before every deadline the predictions are saved, then compared with real points and with FPL's own official estimate.
- **League table:** live from football-data.org, or calculated from FPL results when no API key is set.
- **Players:** search and sort every FPL player by points, price or name.
- **Find your team ID:** a step-by-step guide for the Premier League app and the website. Paste your Points page link and it pulls out the ID for you. `myteam.html?id=1234567` opens a team directly.
- **Machine-learning model:** a LightGBM model trained on five seasons of match data predicts every player's points; the Accuracy page compares it with the formula and FPL's own estimate. See [ml/README.md](ml/README.md).
- **Transparent model:** click any player to see exactly where their points come from. All formulas are in [docs/prediction-model.md](docs/prediction-model.md).

## Run it

With Docker (app + Postgres):

```bash
docker compose up --build
```

Then open http://localhost:8080. The first data sync from FPL takes a few seconds.

Without Docker, start Postgres (`docker compose up db`) and run:

```bash
./mvnw spring-boot:run
```

Optional live league table: get a free key at https://www.football-data.org/client/register and put `FOOTBALL_DATA_API_KEY=your-key` in a `.env` file next to `docker-compose.yml` (it is git-ignored).

## Put it online (free)

Render (app) + Neon (Postgres and object storage), both free with no credit card. Pushes to `main` deploy automatically on Render. GitHub Actions keep it fresh: `sync.yml` syncs FPL data every 30 minutes and `keepalive.yml` pings the app every 10 minutes so the free server sleeps less (cron-job.org works as an alternative scheduler). Step-by-step: [docs/deploy.md](docs/deploy.md).

## API

| Endpoint | Description |
|---|---|
| `GET /api/my-team/{teamId}?horizon=3&freeTransfers=` | Transfer and captain advice for an FPL team |
| `GET /api/projections?horizon=3&position=MID&limit=50` | Expected points per player per gameweek |
| `GET /api/accuracy` | Predicted vs. actual points per gameweek: formula, ML model and FPL official |
| `GET /api/accuracy/{gw}` | One gameweek's biggest hits and misses |
| `GET /api/accuracy/{gw}/download` | That gameweek's saved predictions as JSON (signed link to Neon Object Storage) |
| `GET /api/standings` | Premier League table |
| `GET /api/fpl/players` | Every FPL player (used by the Players page) |
| `POST /api/sync` | Sync FPL data into the database now (also runs on startup and every 30 minutes). Needs `X-Sync-Token` or `?token=` when `SYNC_TOKEN` is set |
| `GET /api/sync/status` | Time of the last successful sync |
| `GET /api/health` | Health check used by Render and the keepalive |

## Tech

Java 21, Spring Boot 3, Python (pandas, scikit-learn, LightGBM) for the ML model, PostgreSQL on Neon, Neon Object Storage (via the AWS S3 SDK), plain HTML/CSS/JS front end (no framework; headings use Barlow Condensed from Google Fonts), JUnit tests (`./mvnw test` runs on an in-memory database, no setup needed).

## Roadmap

- Use the ML model's predictions for transfer advice once it has beaten the formula over several gameweeks

- Mini-league rival comparison
