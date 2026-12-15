# Mars OC Command v0.1

Experimental read-only companion for Project Mars. Open oc.html on the same GitHub Pages site, click Try demo, then use Load / refresh with your own authorized Torn API key. No Python or browser extension required.

## Features
- Active OC roster, vacant roles, checkpoint pass rates (CPR), required item IDs and availability, member status and ready timestamps.
- Configurable CPR warning (default 70%; not an official success threshold).
- Members not enrolled, based on explicit roster flags.
- Requested 30-day completed history, reward money, respect and recognized outcomes.
- CSV export of active roles, with spreadsheet formula escaping.

## How it works
One self-contained HTML file contains CSS, API requests and JavaScript rendering. The official API v2 faction/members and faction/crimes endpoints provide data. Requests use an Authorization header, are spaced at least 1.2 seconds apart and follow offset pagination up to 20 pages per query. API keys and records are not written to browser storage or GitHub. Refresh manually, reentering your key each time; Clear session removes displayed data. Exported files may contain private faction information; keep them private.

## Permissions and limitations
Use the lowest access custom or Limited key that permits the required faction selections. API permissions may need to be granted by leadership. Never share a password or commit API keys. Data is only a snapshot; verify readiness and member availability inside Torn. A role's CPR is not the overall probability of success, and vacant roles cannot be scored for prospective members using this data. The tool does not automate any gameplay or distribute payouts. A failed API request leaves the prior snapshot displayed; check its age. Pagination and concurrent faction changes can affect coverage. Live Torn connectivity, the API's current pagination behavior, and browser deployment still need testing. 

Official API: https://www.torn.com/api.html
