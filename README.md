# 6529 Bunker — FREEDOM Protocol

A static, browser-based bunker dashboard for the 6529 ecosystem.

## Files

- `index.html` — the complete dashboard and its monitor interfaces.
- `bunker.webp` — the bunker background artwork.
- `rana.gif` — the animated MemeJumper artwork linked to the game.

## Run locally

The dashboard uses browser `fetch()` requests to public data sources, so serve it over HTTP rather than opening `index.html` directly as a `file://` URL.

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Deployment

This is a static site. No framework, package installation, or build step is required.

For a static hosting provider such as 4EVERLAND Hosting:
- Framework / preset: Other (static)
- Build command: leave empty
- Output directory: leave empty (serve the repository root)
- Entry file: `index.html`

Keep `index.html`, `bunker.webp`, and `rana.gif` together in the published root. Their relative paths are used by the page.

## External data and links

The dashboard requests public JSON data from the Casa NUA `6529-network-data` GitHub repository and country geometry from the Natural Earth GeoJSON repository. An internet connection is required for those live panels.

The MemeJumper monitor links to the IPFS CID configured in `index.html`.

The Daemon and Freedom book hotspots link to Daniel Suarez's official book pages. The disclaimer in the interface states that the 6529 Bunker is an independent project and is not affiliated with, endorsed by, or sponsored by Daniel Suarez or his publishers.

## Notes

- The market figures shown in the P7 The Memes Ecosystem Stats panel are a dated snapshot embedded in the HTML, not a live market feed. Update them manually if you want to publish newer figures.
- The site references external services. Their availability, CORS policies, gateways, and data formats are outside this repository's control.
