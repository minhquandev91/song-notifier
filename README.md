# Song Notifier

<img src="tools/icon1024.png" width="128" align="right" alt="icon">

A tiny macOS menu bar app that pops up a notification whenever the song changes —
in **any browser** (Edge, Chrome, Safari… e.g. YouTube, YouTube Music, Spotify Web),
**Apple Music**, or **Spotify**.

```
┌──────────────────────────────────────────┐
│ 🎧 Song Notifier                     now │
│ Với Anh Em Vẫn Là Cô Bé                  │
│ KAI Hâm Nhạc                             │
└──────────────────────────────────────────┘
```

## How it works

- Reads the system **Now Playing** info (the same data shown in Control Center) via
  [`media-control`](https://github.com/ungive/media-control), which is **bundled inside the app**: nothing else to install.
  Apple restricts direct access to this on macOS 15.4+; `media-control` works around it.
- If macOS retains a paused browser sound (for example, Google Calendar), checks the running Spotify app
  every 2 seconds and uses its active track instead. Playback controls then target Spotify directly.
  macOS may ask once for permission to control Spotify. An actively playing system source keeps priority.
- Waits ~1 s after a change so late-arriving artist/album metadata lands in the same popup,
  and notifies once per track title (pause/resume does not re-notify).
- Shows the song rolling through the menu bar, custom animated **GIF / WebP / PNG** icons, or **both side by side**
  (with no `♫` prefix). Click the menu bar item for a now-playing card: the player's artwork on the left (click it
  to jump to the player); title, artist, a **seek bar**, and **⏮ ⏯ ⏭** icon buttons on the right (works for any
  player), with a small soundwave that moves while music plays. Below it: **Show popups**, **Recently Played**,
  **Recommendations**, **YouTube categories**, **Menu Bar GIF**, **Settings…**, and **Quit**.
- **Menu bar GIF / WebP animations:** add one or more `.gif`, animated `.webp`, or `.png` files via
  **Settings → Add…** or **Menu Bar GIF → Add GIF / WebP…** (saved in
  `~/Library/Application Support/SongNotifier/menubar-gifs/`). Solid white outer backgrounds are stripped
  automatically while preserving white details inside the artwork, and sliders let you scale the animation from
  **100% to +40%** and multiply it into **1x–5x** side-by-side clones.
- Click a popup to jump to the player: the app comes to the front, and in Edge/Chrome/Brave/Vivaldi/Safari
  the tab playing the song is selected (macOS asks once to allow controlling the browser).
- Keeps a **Recently Played** list in the menu: the last 10 songs, each with how many times it played.
  The song's **link is stored with the row** (read from the browser tab while it plays), so picking a row goes
  back to that song — the tab is selected if it is still open, and if it is not, the stored link is opened in
  the same browser. **Clear Recently Played** empties the list; turn the whole thing off in Settings to keep
  nothing.
- **Recommendations:** pulls similar-artist tracks from your **Last.fm** recent listening (cached for 10 minutes)
  and, when Spotify API credentials are configured, resolves direct Spotify track URIs so clicking a song opens
  directly in the Spotify app (or Spotify Web if Spotify isn't installed).
- A **seek bar** on the menu card shows the elapsed and remaining time and moves while the song plays.
  Click or drag it to jump: the thumb follows your mouse, one seek is sent when you let go, and the thumb
  stays where you clicked until the player catches up.
- A **YouTube categories** submenu opens a YouTube search or feed (All, From same artist, Youth music, Rapping,
  Related, For you, Recently uploaded) in your default browser. It is manual only; steering never uses it.
- Runs as a background app (`LSUIElement`, no Dock icon).

## Settings

Open from the menu bar item (or by opening Song Notifier again if the item is hidden):

- **Launch at login:** regular macOS login item (listed in System Settings → General → Login Items).
- **Menu bar display:**
  - **Show in the menu bar:** master toggle for the menu bar item.
  - **Show GIF in the menu bar:** pick from your added animations, **Add…** new `.gif` / `.webp` / `.png` files,
    **Remove** custom ones, and adjust **GIF size** (`100%` to `+40%`) and **GIF clones** (`1x` to `5x`) with live
    sliders (also accessible via **Menu Bar GIF → Size / Clones** in the dropdown).
  - **Show song title in the menu bar:** show the current song title alone or alongside the GIF, with
    **Roll long titles across the menu bar** and **Menu bar size** (`1x`, `0.8x`, or `0.5x` width).
- **Notifications & history:**
  - **Show a popup when the song changes:** turn popups off to keep just the menu bar item.
  - **Keep a list of recently played songs:** shows/hides the Recently Played submenu.
  - **Steer away from repeated songs automatically:** Song Notifier records lifetime play counts for every detected
    track in its local history (while showing the newest 10 in the menu) and uses that history to skip previously
    played tracks with `next-track`. It never modifies YouTube history, only acts within the first 5 seconds of a
    track (never mid-song), and waits 45 seconds between automatic skips.
- **API credentials (optional):** enter **Last.fm** (API Key + Username) and **Spotify** (Client ID + Client Secret)
  credentials to power the **Recommendations** submenu.

## Install

### Homebrew (easiest)

```sh
brew tap minhquandev91/tap
brew trust minhquandev91/tap
brew install --cask song-notifier
```

Recent Homebrew versions refuse to load anything from a tap you haven't trusted (the error says
`Refusing to load ... from untrusted tap`), hence the `brew trust` line. Older versions don't have it; skip it there.
Then open **Song Notifier** and tick **Launch at login** if you want it at startup.

### Manual download

1. Download `SongNotifier-<version>.zip` from the [latest release](https://github.com/minhquandev91/song-notifier/releases/latest),
   unzip it and move **SongNotifier.app** to `/Applications` (or `~/Applications`).
2. The app is signed ad-hoc (not notarized), so macOS blocks the first launch: right-click the app → **Open** → **Open**,
   or run `xattr -dr com.apple.quarantine /Applications/SongNotifier.app`.

Requires macOS 13+ on Apple Silicon (tested on macOS 27). Nothing else needs installing.

## Build from source

```sh
brew tap ungive/media-control && brew install media-control   # only so build.sh can copy it into the app
./build.sh
```

`build.sh` compiles the app into `~/Applications/SongNotifier.app`, renders the icon, signs it ad-hoc, and starts it
(it also removes the pre-0.2.0 launchd agent). On first run the Settings window opens: tick **Launch at login**
if you want it at startup, and allow notifications from **Song Notifier** when macOS asks
(or in System Settings → Notifications).

UI layout check: `~/Applications/SongNotifier.app/Contents/MacOS/song-notifier --snapshot /tmp/ui` renders the
menu card and settings window (light and dark) to PNGs without showing anything on screen, and writes the menu
structure to `menu.txt` / `menu-empty.txt`. `--history-test` checks the list end to end — de-duplication,
play counts, stored links, cap, persistence and clear (against a throwaway defaults suite), then feeds
synthetic media-control lines plus the live song through the app's own detection path and prints the
resulting menu. `--focus-test` checks the browser navigation (it activates a browser, so run it on purpose):
`--focus-test` follows what is playing now, `--focus-test "<title>"` a given song, `--focus-test --row N`
row N of the real list, and `--focus-test --open-url` the stored-link branch — all through the same handler
a click calls.

Playback-source regression check:
`~/Applications/SongNotifier.app/Contents/MacOS/song-notifier --source-test`
checks paused Calendar versus Spotify, source changes, metadata isolation and control routing without
changing playback or history. Add `--live` while Spotify is playing to verify actual metadata access from
the installed app (may request Automation permission); it does not issue playback commands.

## Custom icon & default menu bar GIF

- **App icon:** drop any square-ish picture at `tools/icon-source.jpg` (or `.png`) and run `./build.sh` —
  it is cropped to a full-bleed square with a ♫ badge (macOS applies the rounded mask). Without it, the code-drawn icon is used.
- **Default menu bar GIF:** drop a GIF at `tools/menubar.gif` before running `./build.sh` to bundle it as
  **Default GIF** in local builds (or add `.gif` / `.webp` / `.png` animations anytime inside the app).

Both personal files are git-ignored, so third-party artwork stays out of the repo.
`./package.sh` builds a shareable `dist/SongNotifier-<version>.zip` (always with the code-drawn icon and no personal artwork).

## Manage

Quit from the menu bar item. Uninstall: untick **Launch at login**, quit, then delete
`~/Applications/SongNotifier.app`, `~/Library/Application Support/SongNotifier` (if you added custom GIFs),
and this folder.

## Files

| File | Purpose |
|---|---|
| `SongNotifier.swift` | The app: reads the `media-control stream` JSON, posts notifications, menu bar item, settings window |
| `Info.plist` | App bundle metadata (bundle id, background-only, icon) |
| `tools/make-icon.swift` | Draws the default icon in code: a nervous pink-haired guitarist girl with headphones |
| `tools/make-icon-from-image.swift` | Turns any picture into an icon (full-bleed square crop + music-note badge) |
| `package.sh` | Runs `build.sh`, then zips the app to `dist/` for sharing |
| `build.sh` | Build + install + (re)start (and remove the old launchd agent) |

## Troubleshooting

- **No popup:** check System Settings → Notifications → Song Notifier, and Focus mode.
- **Old icon showing:** `killall NotificationCenter Dock` (macOS caches icons).
- **Blank icon in the popup:** macOS caches the notification icon per bundle id, including a blank
  one from a build that had no icon yet. Bump `CFBundleIdentifier` in `Info.plist` and rebuild.

## License

[MIT](LICENSE): free to use, modify and distribute.

The app bundles [`media-control`](https://github.com/ungive/media-control) and
[`mediaremote-adapter`](https://github.com/ungive/mediaremote-adapter) by Jonas van den Berg (BSD 3-Clause);
see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

Copyright © 2026 RedhairedQuan
