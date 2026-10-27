# CloudScope

One page, three tabs:
- **Live** - the KMLB hybrid live viewer (`/kmlb_cloudscope_live/`)
- **Climatology** - the KMLB hybrid climatology (`/kmlb_cloudscope_climo/`)
- **Case studies** - the countdown replays vs the LWO logs (`/cloudscope_cases/`)

Each tab shows its page full-screen, loaded the first time the tab is opened. Each tab also shows a
line of its own data: the live radar's time and age (red when over 20 minutes old), the
climatology's period, and the number of countdowns replayed. Links go straight to a tab:
`/cloudscope/#live`, `#climatology`, `#cases`.

## Setup
1. Create the repo `cloudscope` (public) and commit `index.html` (no workflow needed).
2. Settings -> Pages -> deploy from the `main` branch, root folder.
3. Open https://nluchetti1.github.io/cloudscope/

The three views keep running from their own repos; nothing here needs updating when they change.
To point a tab elsewhere, edit `VIEWS` at the top of the script.
