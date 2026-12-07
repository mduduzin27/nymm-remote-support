# NYMM Remote Support

Automated custom-branded [RustDesk](https://github.com/rustdesk/rustdesk) client builder for **NYMM Projects**, pre-configured for `rustdesk.nymmprojects.co.za`.

## Pre-configured Client Settings

Every built binary ships with:
- **App Name:** `NYMM Remote Support`
- **ID Server:** `rustdesk.nymmprojects.co.za`
- **Relay Server:** *(blank — uses ID server)*
- **API Server:** *(blank)*
- **Public Key:** `GJwXpLTZQnQaDghFCcFeGYphdESaCPV7yC474dGL02Y=`

## Workflows

- **NYMM Auto-Sync Upstream RustDesk** (`.github/workflows/nymm-auto-sync.yml`): Runs every **Monday at 03:00 SAST** (`0 1 * * 1` UTC). Checks upstream `rustdesk/rustdesk` for a new release and automatically triggers a build when a newer version is available.
- **NYMM Remote Support Release** (`.github/workflows/nymm-release.yml`): Checks out the target upstream `rustdesk/rustdesk` tag, overlays NYMM branding and server/key defaults via `scripts/apply-nymm-config.py`, builds **Windows x64 (`.exe` + `.msi`)**, **macOS Apple Silicon (`.dmg`)**, **Android ARM64 (`.apk`)**, and **Linux x64 (`.deb`)**, and publishes a versioned GitHub Release (`v<version>-nymm`) with `SHA256SUMS.txt` and `manifest.json`.

## Portal Deployment

The VPS (`rustdesk.nymmprojects.co.za`) runs `rustdesk-client-sync.timer` every 30 minutes to pull new releases from this repository, verify SHA-256 checksums against `manifest.json`, and atomically update `/var/www/rustdesk/downloads/`.
