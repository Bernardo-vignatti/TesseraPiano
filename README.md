<div align="center">

<img src="src/tessera_piano/resources/icons/tessera-48.png" width="64" alt="">

# Tessera Piano

**A MIDI library and musical performer for Roblox pianos.**<br>
Imports a song, shapes the phrasing and pedal, and plays it through the keyboard in Visual Pianos.

[![Checks](https://github.com/Bernardo-vignatti/TesseraPiano/actions/workflows/checks.yml/badge.svg)](https://github.com/Bernardo-vignatti/TesseraPiano/actions/workflows/checks.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-d9a441)](LICENSE)
![Windows](https://img.shields.io/badge/Windows-10%2F11%20x64-2b2b2b)
![Python](https://img.shields.io/badge/Python-3.12-3776ab?logo=python&logoColor=white)
![Qt Quick](https://img.shields.io/badge/Qt%20Quick-PySide6-41cd52?logo=qt&logoColor=white)

[**Download**](https://github.com/Bernardo-vignatti/TesseraPiano/releases/latest) · [Leia em português](README.pt-BR.md) · [Development guide (pt-BR)](docs/development.md) · [Changelog](CHANGELOG.md)

<img src="docs/images/player.png" alt="Tessera Piano playing a song" width="100%">

</div>

## Why it exists

Playing a MIDI file by pressing keys usually sounds mechanical and loses the pedal. Tessera Piano treats the file as music: it plans phrasing, articulation and sustain before the first key is sent.

## Features

| | |
|---|---|
| 🎼 **Library** | Import MIDI, `piano.json` or TXT sheets, or pick from the included classical pieces. |
| 🎹 **61 or 88 keys** | Adapts the notes to the range of the instrument. |
| 🎭 **Interpretation** | *Original*, *Natural* or *Expressive*, with adjustable intensity. |
| 🦶 **Sustain pedal** | Uses the pedal in the MIDI, or creates contextual pedaling when there is none. |
| 🖥️ **Desktop app** | Light and dark themes, reduced motion, shortcuts, drag and drop and system tray. |
| 🔐 **Signed updates** | Every download is checked against a signed manifest and SHA-256. |
| 🛑 **Safe stop** | Changing windows interrupts playback, so keys never go to another program. |

## How it works

```mermaid
flowchart LR
  A[MIDI, JSON or TXT] --> B[Musical model<br>tracks, tempo, pedal]
  B --> C[Interpretation<br>phrasing and sustain]
  C --> D[Schedule]
  D --> E[Windows key events]
  E --> F[Roblox piano]
```

The app checks that the selected window belongs to Roblox and sends ordinary key presses through Windows. It never reads or changes the game's memory.

## Getting started

1. Download and run the installer from the [latest release](https://github.com/Bernardo-vignatti/TesseraPiano/releases/latest). Python is already included.
2. Choose a song and a range of 61 or 88 keys. For 88, also enable **88key** in the game.
3. Open a piano in [Visual Pianos](https://www.roblox.com/games/5593470048/Visual-Pianos) and close the chat.
4. Press **F6** and select the game during the countdown.
5. Press **F8** or **Esc** to stop.

The installer has no Windows publisher certificate, so SmartScreen may show a warning.

## Development

```powershell
py -3.12 -m venv .venv
.venv\Scripts\python -m pip install -r requirements-dev.lock
.venv\Scripts\python -m pip install -e . --no-deps
.venv\Scripts\python -m tessera_piano
.venv\Scripts\python -m pytest -q
```

Every push runs the tests, Ruff, a real interface check with simulated keyboard output and a secret scan of the Git history. The [development guide](docs/development.md) covers building and releasing.

<details>
<summary><b>Project structure</b></summary>

```
src/tessera_piano/   musical model, import, interpretation, playback, updates and QML interface
tests/               logic and compatibility tests
scripts/             build, signing, interface and installation checks
packaging/           launcher, installer and license texts
repertoire/          source scores with their credits
docs/                development guide and images
```
</details>

## Known limitations

- Windows only.
- A computer keyboard sends no velocity, so note volume depends on the game.
- Automated tests do not verify the sound the game produces.
- The interface is in Portuguese.

## Privacy

No telemetry. Songs and preferences stay in `%LOCALAPPDATA%\TesseraPiano`. The only network access is the optional check for new versions on GitHub.

## License

Code under [MIT](LICENSE). Songs and dependencies keep their own [licenses and credits](THIRD_PARTY_NOTICES.md). Independent project, not affiliated with Roblox or Visual Pianos.
