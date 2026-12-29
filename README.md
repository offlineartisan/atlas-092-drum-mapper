# atlas-092-drum-mapper

**Kit translator** · Translate MIDI notes between drum maps.

![Atlas 092 Kit translator CLAP editor with From, To, Spread and Strength controls](docs/screenshot.png)

[More in Drums and beats](https://github.com/offlineartisan/gedk-atlas#drums-and-beats) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [insomnimus/drum-mapper](https://github.com/insomnimus/drum-mapper) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — MIDI drum map converter for major drum libraries

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-092-drum-mapper/releases) page:

- **Linux (`x86_64`)**: `atlas-092-drum-mapper-linux-x86_64.clap.tar.gz` — extract `atlas-092-drum-mapper.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-092-drum-mapper-macos-arm64.clap.tar.gz` — extract `atlas-092-drum-mapper.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=92 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_092_drum_mapper.so` to `atlas-092-drum-mapper.clap`.
On macOS, package `target/release/libatlas_092_drum_mapper.dylib` into `atlas-092-drum-mapper.clap/Contents/MacOS/atlas-092-drum-mapper`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
