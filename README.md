# Warhorse Pro — Public Releases

**Live and breathe music, together.**

This repository hosts official public installers and Ed25519-signed update manifests (latest.json) for **Warhorse Pro** by Wings Studio.

## Download

Grab the latest Windows playtest installer from the [Releases](https://github.com/PeytonHeinz/warhorse-releases/releases/latest) page:

- **Windows (x64) — Live Now:** [WarhorseProSetup-1.0.0-alpha.3-x64.exe](https://github.com/PeytonHeinz/warhorse-releases/releases/latest/download/WarhorseProSetup-1.0.0-alpha.3-x64.exe) — zero-UAC per-user installer with the complete DAW (52 stock devices incl. Ira-8 & Terrarium), ONNX Runtime, **13 studio drum kits + 20 breaks (228 WAVs)**, **8 CC0 Granulator textures**, and **3 offline Orchestrator starter instruments**. Additional Orchestra packs and local AI Stem Splitter models can be added in 1 click inside the DAW or during setup.
- **macOS & Linux:** Coming soon.

> **Windows SmartScreen note:** Early alpha playtest builds are not Authenticode code-signed yet. If SmartScreen appears on first launch, click **More info → Run anyway**.

## Updates

Warhorse Pro verifies every update manifest with an embedded Ed25519 public key and verifies installer SHA-256 digests before offering a quiet restart-to-update (never interrupting playback, recording, or live rooms).