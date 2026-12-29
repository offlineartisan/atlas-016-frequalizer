# atlas-016-frequalizer

**Contour bank** · Isolate and tune groups of parametric EQ bands.

![Atlas 016 Contour bank CLAP editor with Bass, Presence, Air and Blend controls](docs/screenshot.png)

[More in EQ and dynamics](https://github.com/offlineartisan/gedk-atlas#eq-and-dynamics) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [ffAudio/Frequalizer](https://github.com/ffAudio/Frequalizer) (BSD-3-Clause) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Parametric EQ with spectrum analyzer

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-016-frequalizer/releases) page:

- **Linux (`x86_64`)**: `atlas-016-frequalizer-linux-x86_64.clap.tar.gz` — extract `atlas-016-frequalizer.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-016-frequalizer-macos-arm64.clap.tar.gz` — extract `atlas-016-frequalizer.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=16 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_016_frequalizer.so` to `atlas-016-frequalizer.clap`.
On macOS, package `target/release/libatlas_016_frequalizer.dylib` into `atlas-016-frequalizer.clap/Contents/MacOS/atlas-016-frequalizer`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
