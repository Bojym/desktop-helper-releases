# Desktop Helper

A Windows desktop hub: browser tab tools, clipboard history, snippets, a command
palette, a process manager with a resource watchdog, a plain-English terminal, a
media saver, file tools (including a PDF editor that edits real text in place),
a yt-dlp video downloader, macros, and folder-watch automation. Lives in the
tray, light/dark, optional start-at-login.

**This repo holds release binaries only.** The source lives in a private repo.

---

## 1. Install the app

1. Download **`Desktop Helper Setup <version>.exe`** from
   [the latest release](../../releases/latest).
2. Run it. **Windows will warn you**: *"Windows protected your PC"*. That is
   SmartScreen reacting to an unsigned installer, not a virus warning — the build
   is not code-signed. Click **More info** → **Run anyway**.
3. It installs for your user only, so it does not ask for admin rights.

That is enough for every desktop feature. Tab features need one more step.

## 2. Install the browser extension

Browsers deliberately don't let a desktop app read your tabs, so a small
companion extension reads them and hands them to the app over a **local-only**
connection (`127.0.0.1`, token-gated — see [Security](#security)).

### Brave, Chrome, or Edge

1. Download **`desktop-helper-extension-chromium-<version>.zip`** and **unzip it**
   (Chromium can't load a zipped extension — you need the folder).
2. Open `brave://extensions` (or `chrome://extensions`, `edge://extensions`).
3. Turn on **Developer mode** (top right).
4. Click **Load unpacked** and select the unzipped folder.

### Zen or Firefox

1. Download **`desktop-helper-extension-firefox-<version>.zip`** — no need to unzip.
2. Open `about:debugging#/runtime/this-firefox`.
3. Click **Load Temporary Add-on** and select the `.zip`.

> **Firefox caveat:** a temporary add-on disappears every time you restart the
> browser, and you'll need to load it again. Firefox only installs add-ons
> permanently if they're signed by Mozilla, and this one isn't.

## 3. Pair them (one time)

1. In **Desktop Helper**, go to **Settings → Browser pairing**.
   - Note the **Port** (default `47615`).
   - Click **Copy token**.
2. Open the extension's **options** page:
   - **Chromium:** `brave://extensions` → *Desktop Helper* → **Details** →
     **Extension options**.
   - **Firefox / Zen:** `about:addons` → **Extensions** → *Desktop Helper* →
     **Preferences**.
3. Paste into **Pairing token**, make sure **Port** matches the app, then click
   **Save & connect**.
4. Back in the app, **Browser pairing** flips from a grey *Not connected* pill to
   your connected browser profile.

Repeat step 2–3 for each browser you want connected; they can all be paired at
once, and the app keeps them separate.

> Your token is generated locally and is unique to your install. Don't paste it
> anywhere public — it's the thing that stops other programs on your machine from
> talking to the app. You can rotate it any time with **Regenerate** (you'll then
> need to re-paste it into each extension).

---

## What needs the extension, and what doesn't

| Works on its own | Needs the extension |
|---|---|
| Clipboard history, snippets, scratchpad | Copy all tab links |
| Process manager + watchdog | Tab search / jump |
| Plain-English terminal | Tab cleanup (duplicates, stale) |
| File tools, PDF editor | Saved sessions (OneTab-style) |
| yt-dlp video downloader | Media saver (images/video on the page) |
| Macros, folder-watch automation | Magnet-link finder |

## Updates

The app checks this repo for new releases and downloads them in the background,
installing when you quit — so nothing interrupts you. You can turn that off, check
manually, or install a waiting update from **Settings → Updates**.

## Troubleshooting

- **The pill never turns green.** Almost always the port doesn't match between the
  app and the extension options page, or the token was pasted short. Copy it again
  with **Copy token** rather than selecting it by hand.
- **It worked yesterday, now Zen won't connect.** Temporary add-ons reset when the
  browser restarts — load it again from `about:debugging`.
- **"Could not register hotkey".** Another program already owns that shortcut.
  Pick a different one in **Settings → Hotkeys**; it'll stick.
- **SmartScreen blocks the installer.** **More info** → **Run anyway**. See above.

## Security

- The local server binds **`127.0.0.1` only** and is never reachable from off your
  machine.
- Connections are rejected unless they come from a browser extension origin, so an
  ordinary web page that probes the port gets refused.
- Every connection must present your **per-install token**, compared in constant
  time. Unauthenticated sockets are dropped after 3 seconds, and incoming messages
  are size-capped and schema-checked.
- The app's UI runs sandboxed with no Node integration and a strict CSP.

Installers here are **not code-signed**. What protects an update is HTTPS to
GitHub plus the SHA-512 recorded in the release's `latest.yml` — not a publisher
signature. If that isn't a trade you want to make, build from source instead.
