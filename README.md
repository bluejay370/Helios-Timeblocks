# Time blocks

A minimal, paper-like daily time blocker for your phone. It's one HTML page with no build step and no dependencies. Your data stays on your device.

## Put it on GitHub Pages

1. On GitHub, create a new **public** repository, for example `timeblocks`.
2. Choose **Add file → Upload files**. Drag in every file from this folder, and keep them at the top level, not inside a subfolder. Then choose **Commit changes**.
3. Open **Settings → Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose **main** and **/ (root)**, then **Save**.
4. After a minute or two, the site is live at `https://YOUR-USERNAME.github.io/timeblocks/`.

## Install it on your iPhone

1. Open the site's address in **Safari**.
2. Tap **Share → Add to Home Screen**, then **Add**.
3. From then on, always open it from the home screen icon. It opens full screen and works without a signal.

The home screen app keeps its own storage, separate from Safari tabs, so blocks you make in a Safari tab won't show up in the app. Use the icon.

## Where your data lives

Your day and your habits are saved on your phone. Nothing is sent anywhere, and nothing is stored in the repository.

A home screen app keeps its data as long as you keep the icon. You can lose it if you:

- delete the home screen icon,
- clear Safari's website data in iPhone Settings, or
- move to a new phone.

To protect your habits, open **Habits → Back up** now and then and save the file to Files or iCloud Drive. **Habits → Restore** loads them back in. To keep a record of your days, choose **Export and clear** when you start a **New day**.

## Updating

Upload the changed files to the repository again, replacing the old ones. The app picks up the new version the next time it opens with a connection. You may need to close it and open it once more.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app |
| `manifest.webmanifest` | App name, colors and icons for the home screen |
| `sw.js` | Lets the app open offline |
| `icon.svg` | Logo (browser tab icon) |
| `icon-192.png`, `icon-512.png` | App icons |
| `apple-touch-icon.png` | iPhone home screen icon |

## Export format

**New day → Export and clear** saves one CSV per day:

`date, category, label, planned_start, planned_end, actual_start, actual_end, minutes, status, habit`

- **status** is `as planned`, `moved`, `unplanned` or `skipped` once you've used **Lock plan**, and `travel` for travel rows.
- **habit** is `yes` for blocks that came from a daily habit.
