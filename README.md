# atlas-018-chowmatrix

**Echo branches** · Branch echoes into a stereo tap pattern.

![Atlas 018 Echo branches CLAP editor with Branch, Ratio, Regen and Blend controls](docs/screenshot.png)

[More in Delay and echo](https://github.com/offlineartisan/gedk-atlas#delay-and-echo) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [Chowdhury-DSP/ChowMatrix](https://github.com/Chowdhury-DSP/ChowMatrix) (BSD-3-Clause) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Infinitely growable branching-tree matrix delay

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-018-chowmatrix/releases) page:

- **Linux (`x86_64`)**: `atlas-018-chowmatrix-linux-x86_64.clap.tar.gz` — extract `atlas-018-chowmatrix.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-018-chowmatrix-macos-arm64.clap.tar.gz` — extract `atlas-018-chowmatrix.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=18 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_018_chowmatrix.so` to `atlas-018-chowmatrix.clap`.
On macOS, package `target/release/libatlas_018_chowmatrix.dylib` into `atlas-018-chowmatrix.clap/Contents/MacOS/atlas-018-chowmatrix`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
