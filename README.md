# DSU Pulse

Student services and campus life prototype for Dayananda Sagar University.

## Run locally

Install Node.js, then start the local preview from this folder:

```sh
node local-server.cjs
```

Open <http://127.0.0.1:8000> in a browser and press Ctrl+C in the terminal when you are done. Don’t open `index.html` directly as a `file://` URL: the public map tile server blocks pages without a web referrer, and browser location access may be unavailable.

The sign-in, listings, requests, registrations, appointments, and other actions are prototype interactions; changes are kept in the current browser session.

The campus map uses Leaflet and OpenStreetMap tiles, so it needs an internet connection. The map’s location control asks for browser permission only when selected; the coordinates stay in the current page session and are not saved. Location access may require HTTPS or localhost, depending on the browser. The original 3D camera view opens in Google Earth from the map page.

## Project files

- `index.html` — app entry point
- `styles.css` — responsive design system and layouts
- `app.js` — screens, sample data, and interactions
