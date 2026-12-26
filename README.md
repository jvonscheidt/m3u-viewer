# m3u-viewer

A fast terminal viewer for large M3U/M3U8 playlists, written in Rust.
Browse, filter, and play IPTV channel lists smoothly — even at 100 MB.

- **Instant startup**: large playlists stream and sort in the background while you browse.
- **Fast search**: live case-insensitive regex (or literal) filtering and a searchable group selector.
- **Xtream Codes**: load live channels directly from a provider, with instant local caching.
- **Programme guide (EPG)**: automatic XMLTV now/next display from playlist headers, Xtream, or `--epg`.
- **VLC playback**: one-keystroke playback with persistent favorites and recently played lists.

## Installation

### WinGet (Windows)

```console
winget install --id jvonscheidt.m3u-viewer --exact
```

### Prebuilt binaries

Download an archive for Windows, Linux, or macOS from [GitHub Releases](https://github.com/jvonscheidt/m3u-viewer/releases).
Verify with the release's `SHA256SUMS`:

```console
sha256sum --check --ignore-missing SHA256SUMS
```

### Build from source

Requires [Rust](https://rustup.rs) (toolchain pinned via `rust-toolchain.toml`) and [VLC](https://www.videolan.org) for playback.

```console
cargo build --release
./target/release/m3u-viewer <playlist.m3u>
```

Or run directly with `cargo run --release -- <playlist.m3u>`.

## Usage

```text
m3u-viewer <playlist.m3u> [--epg <url-or-file>] [--vlc <path>] [--vlc-reuse-instance]
m3u-viewer --xtream <server> --username <user> --password <pass> [options] [--save-config]
m3u-viewer [--vlc <path>]                  # uses saved Xtream credentials
m3u-viewer --help | --version
```

| Option | Description |
| --- | --- |
| `<playlist.m3u>` | Local `.m3u` or `.m3u8` file (UTF-8, with Windows-1252 fallback). |
| `--xtream <server>` | Load live channels from an Xtream Codes server (requires `--username` and `--password`; defaults to `http://`). Streams via `get.php` and falls back to `player_api.php`. |
| `--epg <url-or-file>` | Load an [XMLTV](https://wiki.xmltv.org) guide (plain or gzipped). Overrides playlist `url-tvg` headers, Xtream `xmltv.php`, and `config.toml`. |
| `--user-agent <ua>` | Custom `User-Agent` header for Xtream requests (e.g. `"VLC/3.0.20 LibVLC/3.0.20"`). |
| `--save-config` | Save Xtream credentials, user agent, EPG source, and VLC path to `config.toml` so future runs need no arguments. |
| `--vlc <path>` | Path to the VLC executable (overrides `PATH` and standard install-location lookup). |
| `--vlc-reuse-instance` | Reuse a single VLC window (`--one-instance`) instead of opening a new window per channel. |
| `-h`, `--help` / `-V`, `--version` | Print usage or version and exit. |

## Key bindings

Press `?` inside the viewer for the full help overlay.

| Key | Action |
| --- | --- |
| `↑`/`↓`, `PgUp`/`PgDn`, `Home`/`End` | Navigate list |
| `/` | Filter channels as you type (regex by default) |
| `g` | Group selector (`/` inside filters groups) |
| `Enter` | Play selected channel in VLC |
| `f` | Toggle favorite (`★`) |
| `F` / `R` / `Tab` | Favorites view / Recents view / Cycle views |
| `e` | Toggle EPG display |
| `Esc` | Clear filter and group |
| `q` | Quit |

### Filtering & EPG

- **Filtering (`/`)** matches channel name or group using a case-insensitive
  [regular expression](https://docs.rs/regex/latest/regex/#syntax) (e.g. `bbc|cnn`, `^sky`, `hd$`).
  Incomplete or invalid regexes temporarily fall back to literal substring matching.
- **EPG (`e`)** loads automatically in the background from `--epg`, the playlist's `url-tvg` header,
  or Xtream's `xmltv.php`, showing now/next programmes matched by `tvg-id` or channel name.
  A `url-tvg` header may list several guides separated by commas; they are merged. It must use
  `http(s)` URLs — only `--epg` and `config.toml` can name a local file.

## Configuration & data

Settings and lists are stored in your platform's config directory:
- **Windows:** `%APPDATA%\m3u-viewer\config\`
- **Linux:** `~/.config/m3u-viewer/`
- **macOS:** `~/Library/Application Support/m3u-viewer/`

| File | Contents |
| --- | --- |
| `config.toml` | Saved CLI options (`--save-config`) and optional settings |
| `favorites.json` | Favorited channel URLs (survives playlist updates) |
| `recents.json` | Recently played channel URLs (newest first, max 50) |
| `m3u-viewer.log` | Diagnostic log (rotated after 30 days) |

Optional settings in `config.toml` (CLI flags always take precedence):
- `epg_url` / `user_agent` — defaults for `--epg` and `--user-agent`.
- `regex_filter = false` — always use literal substring matching instead of regex.
- `vlc_reuse_instance = true` — same as `--vlc-reuse-instance`.
- `vlc_prewarm = false` — disable background pre-reading of VLC plugins at startup.

Cached Xtream playlists are stored separately in the per-user cache directory
(`%LOCALAPPDATA%\m3u-viewer\cache\` on Windows, `~/.cache/m3u-viewer/` on Linux,
`~/Library/Caches/m3u-viewer/` on macOS) so the last downloaded list opens immediately while refreshing.

> **Security notes:** Xtream credentials passed on the command line are visible in shell history
> and process lists, and saved credentials are stored in plaintext in `config.toml` (mode `0600`
> on Unix) and in cached/saved stream URLs. Only network stream URLs (`http`, `https`, `rtsp`,
> `rtmp`, `rtp`, `udp`, `mms`, `srt`, etc.) are passed to VLC; local paths and flags are refused.
> Likewise, a playlist's `url-tvg` header can only name `http(s)` guides, never files or shares.
