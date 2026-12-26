# Warhorse Pro — Public Releases

**Live and breathe music, together.**

This repository hosts official public installers and Ed25519-signed update manifests (`latest.json`) for **Warhorse Pro** by Wings Studio.

## Download

Grab the latest installer from the [Releases](https://github.com/PeytonHeinz/warhorse-releases/releases/latest) page:

- **Windows (x64):** `WarhorseProSetup-<version>-x64.exe` — zero-UAC per-user installer with the complete DAW, ONNX Runtime, 9 studio drum kits + 18 breaks, and 3 offline Orchestrator starter instruments. Optional 32-instrument Orchestra library and local AI Stem Splitter models can be added during setup or in 1 click inside the DAW.
- **macOS (Apple Silicon / Intel):** `WarhorsePro-<version>-macos-<arch>.dmg` (published via CI on release tags)
- **Linux (x64):** `.AppImage` and `.deb` (published via CI on release tags)

## Updates

Warhorse Pro verifies every update manifest with an embedded Ed25519 public key and verifies installer SHA-256 digests before offering a quiet restart-to-update (never interrupting playback, recording, or live multiplayer rooms).
