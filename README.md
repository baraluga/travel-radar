# Travel Radar

Static HTML/CSS/JavaScript dashboard, seeded with 34 real Philippine-market flight quotes. No dependencies or backend.

## Setup
1. Settings → Secrets and variables → Actions → New repository secret: HASDATA_API_KEY.
2. Settings → Pages → Build and deployment → Source: GitHub Actions.
3. Actions → Travel Radar → Run workflow (select refresh only when you want to use an API credit).

Pushes to main deploy the existing snapshot without API calls. Scheduled refreshes at 08:17 and 20:17 PHT (subject to GitHub delays) use one API call each. Manual refresh is optional. Successful refreshes commit the snapshot to main for history. Verify HasData quota before extra runs. Public inactive repositories may have schedules disabled by GitHub.

Open site/index.html directly for local preview. Node 22 runs scripts/fetch.mjs with HASDATA_API_KEY set in the environment. Never commit credentials.

Passenger count is assumed from the query, not explicit in the response. Verify fare and passengers on Google Flights. Weekdays include outbound and return dates; holidays are not deducted. Public repository and Pages expose flight snapshots.