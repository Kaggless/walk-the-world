# Walk the World — Melbourne to Sydney

A phone-friendly progressive web app prototype. It supports manual walk entries, local progress storage, an OpenStreetMap display, destination milestones, and an Apple Shortcuts URL hand-off.

## What works in this prototype
- Manual kilometre entry with a date.
- Cumulative distance and progress toward the 986.1 km Melbourne–Sydney challenge.
- Map with a virtual marker interpolated between milestone towns.
- Town discovery cards and unlock states.
- Recent walk history, JSON export/import.
- Shortcut hand-off URL parameters: `addkm`, `date`, `source=health`, `id`.
- Installable home-screen PWA when hosted over HTTPS.

## Important limitations
- This is a prototype, not a published App Store app.
- A web app cannot directly read Apple Health / HealthKit. The included Shortcut bridge requires the user to create and run a Shortcut on the iPhone.
- The app stores data in that browser's local storage. It does not yet sync across devices or have cloud backup.
- The map line joins town coordinates as an illustrative corridor. It is not a turn-by-turn pedestrian route or proof of footpath access.
- Map tiles and the Leaflet library require internet access.
- The first version of the Shortcut should be run manually to validate the Health action names and units on the user's iOS version before creating an automation.

## Free hosting with GitHub Pages
1. Create a GitHub account if needed.
2. Create a new public repository named `walk-the-world` (GitHub Pages is free for public repositories).
3. Upload all files from this folder to the repository root.
4. In repository Settings → Pages, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for the Pages URL, usually `https://YOUR-USERNAME.github.io/walk-the-world/`.
6. Open that URL in Safari on the iPhone → Share → Add to Home Screen.

Keep the repository public only if you are comfortable with the source code being public. The app does not include private health data in the repository; journey entries remain in local browser storage.

## Apple Health Shortcut bridge
The app accepts a URL such as:

`https://YOUR-USERNAME.github.io/walk-the-world/?addkm=4.25&date=2026-12-23&source=health&id=health-2026-12-23`

The `id` prevents the same daily import being added twice. Opening the URL adds the distance to the app on that device.

### Build the Shortcut on iPhone
Action names can vary slightly by iOS version:
1. Open **Shortcuts** → `+` → Add Action.
2. Search for the Health action **Find Health Samples**.
3. Set Type to **Walking + Running Distance**. Filter Start Date to **is yesterday** (or choose the date range you want). If the filter UI does not offer “yesterday”, use a date variable for the start and end of the previous day.
4. Add **Get Details of Health Samples** and choose **Value**.
5. Add **Calculate Statistics** and choose **Sum**. Confirm the resulting measurement is in kilometres. If it is in metres, divide by 1000.
6. Add **Format Number** (for example 2 decimal places).
7. Add **Current Date**, format it as `yyyy-MM-dd` for the date being imported.
8. Add **URL Encode** only if needed for variables; decimal numbers and ISO dates need no encoding.
9. Add a **Text** action containing this URL, replacing the base with your published GitHub Pages URL:
   `https://YOUR-USERNAME.github.io/walk-the-world/?addkm=[FORMATTED_KM]&date=[YYYY-MM-DD]&source=health&id=health-[YYYY-MM-DD]`
   Insert the formatted distance and date variables using the Shortcuts variable picker rather than typing the square-bracket placeholders.
10. Add **Open URLs**.
11. Run it once and check that the distance added matches the Health app's Walking + Running Distance for that day.

### Avoiding double counting
The Shortcut imports a daily total. Do not run it more than once for the same date unless you first remove the previous imported entry. The app uses a stable daily ID to block repeat imports. If you prefer to import today's partial total, use a different date/ID strategy and understand that re-running a cumulative daily total will be blocked.

### Automation
After testing the Shortcut manually:
1. In Shortcuts, open **Automation** → **New Automation** → **Time of Day**.
2. Choose a time after your usual walking day, set it to run daily.
3. Select the Shortcut and choose **Run Immediately** if offered.
4. iOS may still request confirmation or restrict background execution depending on version and permissions. Check the automation history and the app's progress. The app needs to be opened on the iPhone to process the URL hand-off.

## Privacy and safety
- Grant Health access only to the Walking + Running Distance data needed.
- Do not put health data or personal details in the public GitHub repository.
- The shortcut URL contains only a distance and date, not raw Health records.
- Keep a JSON export backup before changing devices or clearing Safari website data.
