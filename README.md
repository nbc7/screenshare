# StreamShare

A single-file, zero-backend viewer page for a [VDO.Ninja](https://vdo.ninja) room. Share **one
permanent link** with your group, watch several live streams in the same room, and let each
viewer choose which stream to watch.

The repository contains no room settings. The room name, password, and stream IDs live only in
the shared link's URL fragment (`#...`), so they are never committed to the repo or sent to the
hosting server.

## Features

- **One permanent viewer link** — no accounts, no build step, no backend.
- **Automatic stream discovery** — lists live streams in the room using the VDO.Ninja iframe API.
- **Watch all or one** — a grid view for everyone, or a solo view for a single stream.
- **Retractable stream sidebar** — collapse the full stream list into a narrow rail of
  letter buttons (the first letter of each display name, plus an icon for **All**). The rail
  sits beside the player instead of on top of it.
- **Mobile friendly** — starts as the compact rail and expands as a drawer on small screens.
- **Uses the whole window** — the viewer fills wide screens edge to edge instead of sitting in a
  narrow centered column, so the player gets the available width and height.
- **Config stays out of the repo** — room name and password come from the URL `#` fragment.
- **Single file** — all markup, styles, and behavior are in `index.html`.

## How it works

```text
https://YOUR-USERNAME.github.io/YOUR-REPO/#room=YOURROOM&password=YOURPASSWORD
                                      │
                                      └─ index.html reads only the # fragment
                                         └─ embeds the VDO.Ninja room iframe
                                            ├─ All:    ?room=…&password=…&scene=0
                                            └─ Stream: ?room=…&password=…&view=ID&solo=1&retry=10
```

- `index.html` reads `room` and `password` from `location.hash`. Nothing is read from normal
  query parameters or hard-coded in the file.
- The page embeds `https://vdo.ninja` in an iframe and periodically asks it for active stream
  IDs with the iframe API (`getStreamIDs`).
- Media flows between VDO.Ninja peers over WebRTC. This page is only the wrapper that switches
  between the room grid view and solo stream views.

## Quick start (GitHub Pages)

1. Create a public repository (or fork this one).
2. Keep `index.html` in the repository root.
3. On GitHub, open **Settings → Pages → Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: `main` (or `master`), folder `/ (root)`
4. Open your Pages URL, typically `https://YOUR-USERNAME.github.io/YOUR-REPO/`.
5. Enter a room name and password, then click **Generate permanent link**.
6. Bookmark or share that link with the people who should be able to watch.

Any static host works the same way (Cloudflare Pages, Netlify, a plain web server, etc.).

### Room name rules

Use only letters, numbers, and underscores, up to 30 characters. VDO.Ninja replaces other
characters with `_` and displays a warning to viewers, so the setup form rejects them.

## Setting up streamers (VDO.Ninja Game Capture)

Each streamer installs [VDO.Ninja Game Capture](https://vdo.ninja/gamecapture) (free) and uses
the same room and password. The **Stream / URL** value is unique per person.

| Where | Setting |
|---|---|
| Main | **Stream / URL** — your display name in the room, unique per person (e.g. `stream1`, `stream2`) |
| Main | **Password** — `YOURPASSWORD` |
| Show advanced settings | **Room** — `YOURROOM` |
| Show advanced settings | **Resolution** and **FPS** — raise from the low defaults (e.g. `1920x1080`, `30` or `60`) |
| Show advanced settings | **Audio Source** — `Selected window/app audio`, microphone `No microphone` for app-only sound |
| Show advanced settings | **Max Viewers** — `10` (or fewer) |
| Show advanced settings | Enable **Prefer newest frame** and **Adaptive bitrate** |

Pick the app window to share, then click **Go Live**. The stream appears in the room
automatically; no change to this page or the permanent link is needed.

To switch apps, click **Stop**, pick the new window, and click **Go Live** again with the same
**Stream / URL**. Viewers keep the same link and page open.

## Using the viewer

- Opens on **All**, showing every active stream in the room as a grid.
- The sidebar lists **All** plus one tab per live stream, using the streamer's display name.
- Click the sidebar's icon button to **collapse** it. The slim rail stays beside the player
  and shows a button for **All** plus one button per stream with the initial letter of its
  display name; hover or use a screen reader for the full name.
- Click any tab or rail button to watch that stream alone. Click **All** to return to the grid.
- Desktop remembers whether the sidebar was collapsed. On small screens the list starts
  collapsed and opens as a drawer that closes after a stream is picked.
- **Refresh** reloads the current view. A stream that starts while you are watching one person
  appears after you click **All**.

## Privacy and limitations

- The `#` fragment is handled by the browser only. It is not sent to GitHub Pages or any static
  host and does not appear in server access logs.
- The repository itself contains no room name, password, or stream IDs.
- Anyone who has the full viewer link can watch and can read the room credentials from the
  page's own requests. That is unavoidable for a browser-based viewer. Share the link only with
  people you trust; if it leaks, create a new room/password and share a new link.
- No analytics, cookies, or server-side code. The only browser storage used is `localStorage`
  for the sidebar collapse preference.
- Streams must be live in the same room to be discovered.
- Default VDO.Ninja rooms use a peer-to-peer mesh: each publisher uploads to every viewer, so
  upload bandwidth grows with the number of viewers. For larger groups or weaker connections,
  use a relay/SFU supported by VDO.Ninja (for example a self-hosted MediaMTX or a Meshcast
  plan); free relay tiers may limit concurrent streams.
- The viewer depends on VDO.Ninja being reachable; VDO.Ninja and Game Capture are separate
  third-party projects.

## Project structure

```text
.
├── index.html   # page markup, styles, and behavior (no dependencies)
└── README.md
```

## Local preview

Open `index.html` in a browser, or serve this folder with any static server. When opened from
`file://`, the link generator uses a placeholder GitHub Pages URL instead of a local path. The
clipboard button may require HTTPS or `localhost`.

## Credits

Uses [VDO.Ninja](https://vdo.ninja) and [Game Capture](https://vdo.ninja/gamecapture) by their
respective authors. This project is not affiliated with them.
