# Post Inspection (offline app)

Tap-to-fill post-inspection data collection for the field team. No Claude account, no sign-in,
works with no signal. Each phone/iPad keeps its own jobs; export a CSV per job and paste it into the
official Post Inspection Excel (columns are already in the client's order).

## Put it online once (free, GitHub Pages)

The app has to be opened from a web address once so the phone can install it; after that it runs offline.

1. On github.com create a new **public** repository, e.g. `post-inspection` (Pages on a free account needs public; the
   repo holds only this app, no job data).
2. Upload these 5 files to it: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`
   (or `git push` this folder).
3. Repository **Settings > Pages > Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder `/ (root)`, Save.
4. After a minute the address is `https://<your-github-name>.github.io/post-inspection/`. Send that link to the team.

## Install on a phone / iPad (each engineer, once, with signal)

- **iPhone / iPad (Safari):** open the link > Share button > **Add to Home Screen**.
- **Android (Chrome):** open the link > menu (three dots) > **Install app** / **Add to Home screen**.

Open it once from the home-screen icon while you still have signal; from then on it works offline.

## Exporting

Open a job > **Export CSV**:
- iPhone/iPad: the share sheet opens - *Save to Files*, email it to yourself, or send it in Teams.
- Android/laptop: the file goes to Downloads.
- If neither works, the CSV text appears under the button: **Copy CSV** and paste into Excel.

Data lives only on that device (browser storage). Export each job when it's done, and don't clear
Safari/Chrome website data or delete the app before exporting.

## Updating the app

Edit `index.html`, change `VERSION` in `sw.js` (e.g. `postinsp-v2`), upload both. Phones pick up the new
version the next time they open the app with signal; their saved jobs are kept.
