# Mahlzeit

A small, private food diary that runs as an installable web app (PWA). It works offline and has no backend, no account, no analytics and no third-party requests. Every entry stays in the browser storage of the device that made it.

The interface is available in German, English and Chinese. The language follows the device on first launch and can be switched in the header.

## Features

- One page per day, with the date and weekday.
- Day fields: weather, mood and appetite (1–5) by default. Fields can be added, renamed or removed, with three field types: choice, scale or text.
- Free-form sections (breakfast, snack, drink, or any custom name), each holding entries of three kinds: a photo, food-group chips or a text note.
- Everything can be edited or deleted: fields, options, food groups, section suggestions and entries. Deletes can be undone.
- An optional daily goal, a progress plate and a 7-day overview.
- Reminders exported as an `.ics` file with a daily recurring event and an alarm.
- JSON backup export and import.

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire app: markup, CSS and JS in one file, with no build step and no dependencies |
| `manifest.webmanifest` | Makes the app installable: name, icons, `display: standalone` |
| `sw.js` | Service worker for offline use (network-first, falls back to cache) |
| `icon-192.png`, `icon-512.png` | App icons. The 512 px icon is also used as the maskable icon |
| `apple-touch-icon.png` | iOS home-screen icon (180×180) |

All files must sit in the same directory. Paths are relative, so the app works from any subpath, for example `https://user.github.io/Mahlzeit/`.

## Deploy

### GitHub Pages

1. Create a **public** repository and push or upload the files to the root of `main`.
2. Go to **Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save**.
3. The app is served at `https://<user>.github.io/<repo>/` after a minute or two.

Use the Pages URL, not the `github.com/.../blob/...` file view.

### Any other static host

Netlify, Cloudflare Pages, Vercel, nginx, S3 and similar hosts all work. Serve the directory as static files over **HTTPS**, which service workers and installability require. No server configuration is needed. `.webmanifest` should be served as `application/manifest+json`, though most hosts handle this automatically.

### Local testing

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

The service worker is only registered on `https:`, so a localhost session runs without offline caching. The app also works when `index.html` is opened directly from disk, but storage persistence can vary by browser in that mode.

## Installing on a phone

- **Android (Chrome):** open the URL, tap ⋮, then **Install app** (on some phones **Add to Home screen**).
- **iOS (Safari):** tap **Share**, then **Add to Home Screen**. Installing it is recommended on iOS: Safari may purge script-writable storage for sites that haven't been visited in 7 days, and home-screen web apps are exempt.

A shortcut created *before* the manifest existed stays a plain browser shortcut. Remove it and install again.

## Privacy and security model

- **No network:** a `<meta http-equiv="Content-Security-Policy" content="connect-src 'none'; form-action 'none'">` blocks `fetch`, XHR, WebSocket, beacons and form submission from the page. No external fonts or scripts are loaded; system fonts only.
- **No permissions:** no notifications, location, camera API or storage access prompts. Photos come from a plain `<input type="file" accept="image/*">`, so the OS picker returns only the file the user selects. Photos are downscaled to at most 900 px and re-encoded as JPEG (q≈0.78) on a canvas before storage, which also strips EXIF metadata such as GPS.
- **The service worker** only caches the app's own same-origin files and never sees user data. Requests to the host are the same requests the browser makes when loading the page.
- `navigator.storage.persist()` is requested silently to reduce the risk of eviction.

## Data storage

Data is stored in IndexedDB, in database `mahlzeit`, object store `kv`:

| Key | Value |
|---|---|
| `cfg2` | Settings: `lang`, `goal`, `fields[]`, `groups[]`, `quick[]`, `rem[]`, `lastMode` |
| `day:YYYY-MM-DD` | `{ f: { <fieldId>: value }, s: [ { id, key\|name, time, c, items: [ { id, photo, groups[], text, ts } ] } ] }` |

Default labels are stored as i18n keys (`key`). Once the user renames an item, the text is stored in `name`. A backup is `{"app":"mahlzeit","v":2,"data":{<key>:<value>,...}}`, and importing it writes each key back into the store.

If IndexedDB is unavailable (for example, in some private modes), the app falls back to in-memory storage and shows a warning.

## Reminders

The app deliberately sends no notifications of its own. Web push would need a push service and a backend. Scheduled local notifications have no reliable cross-browser web API.

Instead, **Settings → Reminders** generates an `.ics` file with one `RRULE:FREQ=DAILY` event per time and a `VALARM` at `TRIGGER:PT0M`. Times are written as floating local times. UIDs are stable per reminder (`mahlzeit-<id>@local`), so re-importing the file updates existing events in calendars that honour UIDs. Opening the file hands it to the system calendar.

On Android, the Google Calendar app may not import `.ics` files directly. In that case, use another calendar app or set alarms in the Clock app.

## Updating

1. Change `index.html` and/or the other files, then deploy.
2. If you change any cached asset other than `index.html`, such as the icons or the manifest, bump `CACHE` in `sw.js` (for example, `mahlzeit-v2` → `mahlzeit-v3`). The old cache is deleted when the new service worker activates.
3. Users get the new version on their next online launch, because fetching is network-first. User data is untouched.
4. Android caches the installed icon and name. Users must uninstall and reinstall to see a new icon.

When changing the data model, keep the existing keys readable or migrate them on load, so that existing entries survive the update.

## Customising

- **Strings:** the `T` object near the top of the main `<script>` holds one dictionary each for `de`, `en` and `zh`. To add a language, add a dictionary with the same keys, add a button to `.langs`, and extend the language detection at the bottom of the script.
- **Default fields, food groups, section suggestions and reminder times:** `DEF()`.
- **Palette:** `PAL` (section colours) and the CSS custom properties in `:root`. Both light and dark themes use `light-dark()`.
- **Icons:** replace the three PNGs, keeping the main motif inside the central ~80% circle so Android's mask doesn't crop it. Then bump the cache version.

## Browser support

The app targets current Chrome/Edge (Android and desktop), Safari 16.4+ (iOS/macOS) and Firefox. It uses `light-dark()` and `color-mix()`. Older browsers still work but fall back to default colours.

## Known limitations

- Data lives in one browser on one device, with no sync. Clearing site data deletes it, so back up regularly.
- Photos are stored inline as data URLs. Several hundred photos can reach the browser's storage quota.
- The app has no in-app notifications. See [Reminders](#reminders).
