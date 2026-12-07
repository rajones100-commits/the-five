# The Five — betting tracker

A mobile-first, read-only dashboard for the existing 52-week Google Sheet. It calculates settled-week totals, cumulative and weekly profit/loss, category performance, the five members' pick records and historical run-rate/no-further-return scenarios. Future/pending rows are excluded from actuals. No betting transactions are made.

## Repository and hosting
The source is a static site; no build or npm dependencies. Keep the repository private where your chosen hosting plan permits it; no real results or access tokens are committed here. A public GitHub Pages site would expose the app code but **not** the spreadsheet records, which are fetched only after Google authorization. Do not publish the spreadsheet or the separate private snapshot preview.

1. Create a repository and push these files to `main`.
2. In the repository's Settings → Pages choose Deploy from a branch → `main` → `/(root)`. Save. GitHub Pages availability depends on your plan.
3. In Google Cloud Console, create/select a project, enable the Google Sheets API, configure the OAuth consent screen with the five users as test users if using testing mode, and create a Web application OAuth client ID. Add your GitHub Pages origin as an authorized JavaScript origin (for example `https://YOUR-USERNAME.github.io`, without the repository subpath).
4. Put the public OAuth client ID and target spreadsheet ID into `config.js` (or enter them in the connection settings). The sheet ID is the part after `/d/` in the original link. Do not add a client secret or credentials.
5. Keep sharing limited to the five intended Google accounts. Give viewers read access; only editors should update the ledger. Open the site, select Connect Google Sheets and authorize read-only access. The API scope permits reading spreadsheets that the signed-in account can access; the app itself requests only the configured tracker ranges.
6. Update the Google Sheet after each week's results. The dashboard refreshes on connection, manually, every five minutes while open, and when returning to the tab. Google access tokens expire; reconnect when prompted.

Official docs:
- https://developers.google.com/identity/oauth2/web/guides/use-token-model
- https://developers.google.com/workspace/sheets/api/reference/rest/v4/spreadsheets.values/batchGet
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Local test
Serve this directory over HTTP, e.g. `python3 -m http.server 8000`, and register `http://localhost:8000` as an authorized JavaScript origin if testing OAuth. The app starts disconnected. The separate local snapshot HTML is a non-live preview, is not part of this repository, and must not be deployed publicly.

The source expects unchanged tab names and ranges: Weekly Bets B6:N58, Group Picks B6:O58, Dashboard B7:G34. Group picks use Win/Loss/Void; a blank pick is excluded. Stakes are based on the five fixed weekly categories (£25 in total). The annual forecast is a mechanical extrapolation rather than predictive advice.
