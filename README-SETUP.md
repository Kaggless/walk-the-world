# Walk the World v2

## Publish an update to your existing GitHub Pages site

1. Download and extract this ZIP.
2. Open your `walk-the-world` repository on GitHub.
3. Choose **Add file → Upload files**.
4. Upload all files from this folder, allowing GitHub to replace the existing files.
5. Commit the changes to `main`.
6. Wait for the Pages deployment green tick, then refresh the site on your iPhone.

## Included
- Multiple saved journeys, pause/resume, manual walking entries.
- Place search using OpenStreetMap Nominatim.
- Pedestrian route request using the public Valhalla OpenStreetMap-based demo service.
- Map, virtual progress marker, basic milestone achievements.
- Local backup export/import.
- URL import bridge: `?addkm=4.25&date=2026-12-23&source=health&id=health-2026-12-23`

## Important limitations
- This is an early prototype. Public geocoding/routing services can be rate-limited or unavailable; route creation requires internet.
- Route distance and map coverage are estimates. Check pedestrian access and safety before using any route in real life. This is not turn-by-turn navigation.
- The current app stores journeys and walks in local browser storage on the device. It does not sync between devices and clearing browser data may erase records; export backups regularly.
- Apple Health is NOT directly connected. The URL import bridge is present, but an iPhone Shortcut must be configured and tested separately. The app cannot read HealthKit itself.
- The map uses Leaflet and OpenStreetMap tiles loaded online. External services and map tiles have their own usage policies.
- Do not store sensitive health information in the public GitHub repository.
