# Project Mars — Web Edition v0.2
Orion Research Laboratories • Shoot for the stars.

A self-contained, read-only Torn faction dashboard. No Python, package installation, server or coding required. Experimental release; live API verification is still required.

## Open immediately
1. Extract the ZIP (if you downloaded it) and double-click `index.html` to open it in Chrome or Edge.
2. Click **Try demo**. The six fictional members have sample history; no API requests are made.
3. Choose a period, search a member, change the weekly target, and try CSV export.
4. Click **Return to live**. Create your own dedicated Limited or custom API key in Torn (Settings > API Keys). The key owner needs faction API access for private contributors. Click **Connect & sync**. Never share keys in GitHub, messages, or screenshots.
5. Optionally enable auto-sync; leave the page visible/open. It checks every 30 minutes while visible. If local-file storage or cross-origin network access is blocked, use GitHub Pages over HTTPS instead.

## Publish on GitHub Pages (one-time, no coding)
The faction leader should own the repository for independence. A public GitHub Pages repository contains source code ONLY. Do not upload backups, reports, keys or live data. A public website is not a private login portal, and code changes by a repository owner can change its behavior; use a trusted copy.

1. Sign in at https://github.com/new and create a **public** repository named `project-mars` (free GitHub Pages hosting; enable README if desired).
2. On the repository page, choose **Add file > Upload files**. Upload `index.html` and optionally this `README.md`. Upload them directly at the repository root, not the ZIP or containing folder. Click **Commit changes**.
3. Go to **Settings > Pages**. Under Build and deployment choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
4. When Pages reports successful deployment, use the actual URL shown in Settings > Pages. It normally has the form `https://YOUR-USERNAME.github.io/project-mars/` (example only; no site has been published by us).
5. Open the HTTPS site and use **Try demo** before entering a real key. Bookmark the published URL.

Official guide: https://docs.github.com/en/pages/quickstart

## Tracking & interpretation
- Gym energy measures cumulative gym training while in the faction, not all energy usage. Drug totals are not Xanax-only. Attacks won are not a full war report.
- Reports compare stored snapshots, not a retrospective download of the entire faction's history. The first sync is a baseline. Full coverage means a starting observation within two hours before the window boundary with no observed roster/counter reset or missing values. Partial windows are not graded. A leave/rejoin between observations cannot always be detected.
- Weekly targets are prorated for 24-hour and 30-day reports; zero turns grading off. The exact measured duration is displayed.
- Battle stats: each consenting member can enter their own permitted key on the leader's device. The application checks key ownership against the last roster and saves a single snapshot. Repeat later for gains; these snapshots are manual, not part of faction auto-sync. Each stat observation period is shown separately. Delete a member's recorded stats using the member dropdown.
- Browser history is stored locally, not in GitHub. It is not encrypted or shared across devices. Browser storage can run out, particularly with large factions and frequent syncs. If warned, export a JSON backup promptly. Backups contain data but no keys. Save periodic backups in a private location; restore replaces all local history. Clearing the browser's site data deletes local records. Do not upload backups to a public repository.
- Keys stay in page memory only and must be re-entered after closing/reloading. The only live network destination used by the dashboard is Torn's API; GitHub hosts the code and receives normal page requests. No telemetry. Keep your browser/device trusted.
- A 403/permission error can indicate restricted faction API access, a key restriction or another server-side rejection. The app shows the status/API code, preserves existing records, and disconnects after a failed sync. Consult https://www.torn.com/api.html for exact codes.

## What the code does
`index.html` contains HTML (the interface), CSS (styling), and JavaScript (application logic). `get()` makes rate-paced HTTPS requests to official v2 endpoints with an Authorization header. `parseRoster`, `parseContrib` and `parseStats` validate responses. `commit` saves snapshots; `delta` computes observed differences; `statReport` computes authorized stat change; `render` updates the dashboard safely with text nodes. `validateDb` validates backup imports. The demo is isolated from live records.

## Testing / limitations
JavaScript syntax check and Chromium DOM tests passed using simulated Torn responses and simulated browser storage: demo, filtering, baseline and partial coverage, stat consent, backup schema, no stored keys, and permission failure preserving history. The test environment blocked navigation to local files and websites, so actual file opening, live CORS, production GitHub deployment, browser persistence and downloads need confirmation on the leader's browser. No live API key was used. This is a separate build; Python-edition SQLite backups are not compatible. No always-on service is provided.
