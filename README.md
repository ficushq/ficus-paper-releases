# Ficus Paper firmware

Signed firmware for Ficus Paper, the small e-paper companion to Ficus.

Built for and tested on the [M5Stack PaperMono Lite](https://docs.m5stack.com/en/core/PaperMono-Lite). It should run on any e-paper device built on the same hardware (the same ESP32-S3 module with 16 MB of flash, panel, touch controller and power chip, wired the same way), but the PaperMono Lite is the only one it is tested on.

A device updates itself over Wi-Fi: it looks for a new release at every start and once a day, says *Update available* on Home, and installs it from Settings when you choose to. Each build is also listed under [Releases](https://github.com/ficushq/ficus-paper-releases/releases). A release file is the application image a device installs as an update, not a complete flash image.

`updates/papermono.json` is the update feed. It names the latest release with its size, SHA-256 and signature. A device installs a release only when that signature was made with a key built into its firmware, and goes back to the firmware it had if the new one does not start properly.

Ficus: https://ficus.sh
