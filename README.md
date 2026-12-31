# Song Notifier

<img src="tools/icon1024.png" width="128" align="right" alt="icon">

A minimal macOS **menu bar display** for your Now Playing music — live rolling song titles,
custom animated **GIF / WebP / PNG** sprites (scalable up to `+40%` and multiplied up to `5x` clones),
playback controls, and optional song-change notifications across **browsers** (YouTube, YouTube Music,
Spotify Web), **Apple Music**, and **Spotify**.

```
┌─────────────────────────────────────────────────────────────┐
│  [GIF ×1–5]  Với Anh Em Vẫn Là Cô Bé — KAI Hâm Nhạc   16:15 │
└─────────────────────────────────────────────────────────────┘
```

## Features

- **Menu bar GIF / WebP / PNG animations:** add and switch between custom animations (white backgrounds removed
  automatically), scale from `100%` to `+40%`, and multiply up to `5x` clones via live sliders or the
  **Menu Bar GIF** submenu.
- **Rolling song title:** show the song title alone, your GIF alone, or both side by side, with adjustable
  width (`1x`, `0.8x`, `0.5x`).
- **Now-playing card:** click the menu bar item for album artwork (click to jump to the player or browser tab),
  seek bar, **⏮ ⏯ ⏭** controls, and live equalizer bars.
- **Optional song-change popups:** get a notification on track changes; click it to jump straight to the playing tab or app.
- **Recently Played & Recommendations:** revisit recent tracks with one click, get Last.fm + Spotify recommendations,
  and optionally skip repeated songs automatically.

## Install

### Homebrew

```sh
brew tap minhquandev91/tap
brew trust minhquandev91/tap
brew install --cask song-notifier
```

### Manual download

1. Download `SongNotifier-<version>.zip` from the [latest release](https://github.com/minhquandev91/song-notifier/releases/latest)
   and move **SongNotifier.app** to `/Applications` (or `~/Applications`).
2. First launch (ad-hoc signed): right-click → **Open** → **Open**, or run
   `xattr -dr com.apple.quarantine /Applications/SongNotifier.app`.

Requires macOS 13+ on Apple Silicon.

## Build from source

```sh
brew tap ungive/media-control && brew install media-control
./build.sh
```

## License

[MIT](LICENSE) — bundles [`media-control`](https://github.com/ungive/media-control) and
[`mediaremote-adapter`](https://github.com/ungive/mediaremote-adapter) (see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)).

---

Copyright © 2026 RedhairedQuan
