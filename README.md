# StefMusic

StefMusic is a local-first desktop music player with a tactile turntable interface.
It is built with **Tauri v2**, a small Rust audio engine, and a dependency-free
HTML/CSS/ES-module frontend.

The interface is currently primarily Chinese, with a built-in English language
switch. The app is designed for Windows; Linux builds are not validated yet.

![StefMusic main window](docs/screenshots/main.png)

## Download

- [Latest Windows release](https://github.com/Stefaniio/StefMusic/releases/tag/v0.1.0)
- Source: [github.com/Stefaniio/StefMusic](https://github.com/Stefaniio/StefMusic)

## Features

- Turntable-style playback with vinyl colours, tonearm, dot-matrix display and
  a fan-shaped lyric view.
- Local library scanning with multiple music folders.
- Album cabinets with drag-and-drop organisation, reordering, rename, deletion,
  multi-select and a dedicated organise mode.
- Playlist view with keyboard navigation, album covers and a blurred album
  background.
- Global search across cabinet tracks, with keyboard navigation.
- Favourites, play statistics, persistent last-play state and user-data
  import/export.
- Built-in skins: dark, white, walnut and silver.
- Chinese / English UI switching.
- Optional online lyrics with LRCLIB, lyrics.ovh and vkeys sources.
- Optional GPU acceleration setting. On integrated GPUs, GPU compositing can
  use noticeable shared system memory; disabling it lowers memory use.
- Window size is remembered after closing the app.
- Windows installer, portable ZIP, and an unsigned build.

## Screenshots

| Cabinet | Playlist |
|---|---|
| ![Cabinet](docs/screenshots/cabinet.png) | ![Playlist](docs/screenshots/list.png) |

![Fullscreen](docs/screenshots/fullscreen.png)

## Supported audio formats

The library scanner currently recognises these extensions:

```text
mp1  mp2  mp3  flac  wav  aif  aiff  aifc  caf  ogg  oga  m4a  m4b  aac
```

Decoding support:

| Format | Status |
|---|---|
| MP1 / MP2 / MP3 | Supported |
| FLAC | Supported |
| WAV / PCM / ADPCM | Supported for common files |
| AIFF / AIFF-C | Supported |
| CAF | Supported for PCM and ALAC; AAC and Opus in CAF are not supported |
| OGG Vorbis | Supported |
| AAC (ADTS `.aac`) | Supported (AAC-LC) |
| M4A / M4B | Supported for AAC-LC and ALAC |

Unusual codecs inside container files, Opus, HE-AAC, WMA, APE, WavPack and DSD
are not supported. If a file appears in the library but does not play, that is a
known limitation rather than a UI bug.

## Windows installation

The installer is **per-machine** and requires administrator approval (UAC).
It installs under `Program Files\StefMusic` and creates Start-menu / desktop
shortcuts.

When the installation directory is read-only for normal users, runtime data is
stored in:

```text
%LOCALAPPDATA%\StefMusic
```

On macOS, data is stored under `~/Library/Application Support/StefMusic`.
On Linux, it is stored under `$XDG_DATA_HOME/StefMusic` or
`~/.local/share/StefMusic`.

The portable ZIP does not require installation. In portable mode on Windows,
data stays next to the executable.

The current build is **unsigned**. Windows SmartScreen may show a warning on
first launch. Only run builds you obtained from the official GitHub Releases
page.

## Build from source

### Prerequisites

- Windows 10/11
- Rust stable with the MSVC toolchain
- Visual Studio Build Tools / C++ workload
- Node.js 18+ and pnpm
- WebView2 Runtime

### Browser preview

```bash
node serve.mjs --port 4310
```

Open `http://127.0.0.1:4310`. Use `?nofx` to disable animations and
`?skin=dark|white|walnut|silver` to preview a skin.

### Desktop development

```bash
pnpm dlx @tauri-apps/cli@2 dev
```

### Windows installer

```bash
pnpm dlx @tauri-apps/cli@2 build --bundles nsis
```

The installer output is written under:

```text
src-tauri/target/release/bundle/nsis/
```

The NSIS configuration uses `installMode: "perMachine"`, which requires
administrator approval for installation.

### macOS build

macOS builds must run on a Mac or a macOS GitHub Actions runner. Build a
universal Intel + Apple Silicon DMG with:

```bash
npx --yes @tauri-apps/cli@2 build --bundles dmg --target universal-apple-darwin
```

The repository includes a **macOS build** workflow
(`.github/workflows/macos.yml`) which can be started from the Actions tab and
uploads the `.dmg` as an artifact.

The current macOS build is unsigned. Gatekeeper may require right-click → Open,
or an Apple Developer ID signature and notarization for public distribution.

### Linux build

Linux builds should run on Linux (or an Ubuntu GitHub Actions runner). Install
WebKitGTK, libappindicator, librsvg, patchelf and ALSA development packages, then:

```bash
npx --yes @tauri-apps/cli@2 build --bundles deb,appimage
```

Linux packaging has not yet been validated as thoroughly as Windows and macOS.

## Project layout

```text
app/                    Static frontend (no build step)
  src/                  main.js, bridge.js, player.js, lyrics.js, i18n.js
  styles/               base.css, device.css, views.css, theme.css
  assets/               Demo media, covers and support assets
src-tauri/              Rust/Tauri desktop layer
  src/lib.rs            Library scan, covers, settings, windows, tray
  src/audio.rs          Audio thread and playback commands
  src/symsource.rs      Symphonia decoding source
  src/scratch.rs        Scratch/speed source
  src/eqsource.rs       8-band EQ source
  src/media.rs          Cover/thumbnail protocol
tools/                  Asset generation and screenshot tools
docs/                   Design notes and selected screenshots
serve.mjs               Static preview server
```

## Privacy

StefMusic has no telemetry and does not upload your music files. By default,
library paths, favourites, statistics and preferences stay on your computer.

Optional online lyrics send the current track title and artist to the selected
lyrics provider. See [PRIVACY.md](PRIVACY.md) for details.

## Known limitations

- Opus, HE-AAC, WMA, APE, WavPack and DSD are not supported; AAC and Opus inside
  CAF containers are also not supported.
- Linux support is not verified; the repository does not currently publish a
  tested Linux build.
- The Windows build is unsigned. The macOS build is also unsigned; Gatekeeper
  may require right-click → Open or a Developer ID signature/notarization.
- macOS support is being brought up through GitHub Actions; tray, audio-device
  and window-manager behavior still need testing on real Macs.
- Tray minimisation is experimental on Windows 11. New tray icons may be placed
  in the taskbar's hidden-icon overflow (`^`) instead of the visible tray area.
- The application is a single-window Tauri app with a large `main.js`; further
  refactoring is welcome.
- The current release is an early `0.1.0` build, not a stable 1.x release.

## Credits

- Tauri, Symphonia, rodio, lofty, image, rfd and the Rust ecosystem.
- Demo audio and covers are generated by the scripts in `tools/`.
- AI-assisted development with DeepSeek.

## License

MIT. See [LICENSE](LICENSE).

Third-party dependency notices are listed in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
