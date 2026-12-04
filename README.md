# Mantis Database Studio — Releases & Issue Tracker

Official public distribution repository, cryptographic checksums, and community issue tracker for **Mantis Database Studio** — a native Rust + Tauri SQL IDE and database workbench.

- **Website & Store**: [https://mantis.zax4r0.dev](https://mantis.zax4r0.dev)
- **Downloads Page**: [https://mantis.zax4r0.dev/downloads](https://mantis.zax4r0.dev/downloads)
- **Latest Release**: [GitHub Releases](https://github.com/zax4r0/mantis-releases/releases/latest)
- **Bug Reports & Feature Requests**: [Open an Issue](https://github.com/zax4r0/mantis-releases/issues/new/choose)

---

## Supported Platforms

| Platform | Package / Binary | Format |
| :--- | :--- | :--- |
| **Linux (x86_64)** | `mantis_<version>_amd64.AppImage` | Portable AppImage (supports in-place OTA updates) |
| **Debian / Ubuntu (amd64)** | `mantis_<version>_amd64.deb` | `.deb` package (`sudo apt install ./...`) |
| **Arch Linux (x86_64)** | `mantis-<version>-1-x86_64.pkg.tar.zst` | Pacman package (`sudo pacman -U ...`) |
| **macOS (Apple Silicon)** | `mantis_<version>_aarch64.dmg` | Apple Disk Image (`.dmg`) |
| **Windows 10/11 (x64)** | `mantis_<version>_x64-setup.exe` | NSIS Installer |
| **Windows 10/11 (Portable)** | `mantis_<version>_x64-portable.exe` | Standalone Portable Executable |
| **Headless Web Server** | `mantis-web_<version>_<os>_<arch>` | Single-file web studio server (no GUI deps) |

---

## Verifying Downloads (SHA-256)

Every release publishes `SHA256SUMS.txt`, per-file `.sha256` digests, and `release-manifest.json`.

**Linux / macOS**
```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
# or on macOS:
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
```

**Windows (PowerShell)**
```powershell
Get-FileHash .\mantis_<version>_x64-setup.exe -Algorithm SHA256
```

---

## Reporting Bugs & Requesting Features

Use the [Issues tab](https://github.com/zax4r0/mantis-releases/issues) to report bugs, crashes, SQL editor issues, driver/plugin feedback, or feature requests.

When filing a bug report, please include:
1. Mantis version (from **About Mantis**)
2. Operating system & architecture (Linux distro / macOS / Windows)
3. Package format (`.AppImage`, `.deb`, `.pkg.tar.zst`, `.dmg`, `.exe`)
4. Steps to reproduce and any relevant logs

---

## Security & Licensing

- **Security vulnerabilities**: Please do not post exploits or sensitive credentials in public issues. Report security concerns privately via [https://mantis.zax4r0.dev](https://mantis.zax4r0.dev).
- **Commercial drivers & plugins**: Licensed extensions are distributed exclusively through authenticated accounts at [https://mantis.zax4r0.dev](https://mantis.zax4r0.dev) and verified offline using Ed25519 signatures and SHA-256 digests.
