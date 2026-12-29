# Omni Bench for macOS

Run AI benchmarks locally and compare your results with published measurements.

**[Download the latest release](https://github.com/beshkenadze/omni-bench-releases/releases/latest)** · Apple silicon · macOS 14 or later

1. Download the `.dmg` from the latest release and open it.
2. Drag **Omni Bench** to **Applications** and open it from there.
3. Choose a model set under **My computer**, or select a specific benchmark.

The app includes the benchmark engine, a Python runtime, WebRTC VAD and a system speech check. The model list depends on locally configured adapters. Additional models and datasets may require downloads. Keep results local or deliberately publish them to the leaderboard.

## Updates

Version 0.3.0 and later check for updates automatically. To check now, use **Omni Bench → Check for Updates…**. If you have 0.2.0, install the current version manually once.

This repository hosts signed releases only. The app and DMG use Apple Developer ID signing and notarization. Sparkle verifies the signatures of the [update feed](https://github.com/beshkenadze/omni-bench-releases/releases/latest/download/appcast.xml) and download. A SHA-256 checksum is included in each release's `manifest.json`.
