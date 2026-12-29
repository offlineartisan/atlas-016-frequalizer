# atlas-016-frequalizer

**Contour bank** · Isolate and tune groups of parametric EQ bands.

![Atlas 016 Contour bank Broadcast Desk CLAP editor with Bass, Presence, Air and Blend controls](docs/screenshot.png)

[More in EQ and dynamics](https://github.com/offlineartisan/gedk-atlas#eq-and-dynamics) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [ffAudio/Frequalizer](https://github.com/ffAudio/Frequalizer) (BSD-3-Clause) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Broadcast Desk UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Parametric EQ with spectrum analyzer

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-016-frequalizer/releases) page:

- **Linux (`x86_64`)**: `atlas-016-frequalizer-linux-x86_64.clap.tar.gz` — extract `atlas-016-frequalizer.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-016-frequalizer-macos-arm64.clap.tar.gz` — extract `atlas-016-frequalizer.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Broadcast Desk** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
