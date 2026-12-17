# AEGIS AI — Official Release Distribution

AEGIS AI is a modular Windows 11 (`win-x64`) desktop application built on `.NET 10` and WPF.

This public repository distributes official binary releases, release notes, integrity checksums, release manifests, and third-party notices for AEGIS AI. Development source code is not distributed in this repository.

---

## Current Release: `v1.0.0` (Unsigned Pre-Release)

- **Version**: `1.0.0` (Private-beta-origin release candidate)
- **Target Platform**: Windows 11 / Windows x64 (`win-x64`, `.NET 10`)
- **Authenticode Signing Status**: **Unsigned** (`signed: false`)
- **Release Assets**: Available on the [Releases page](https://github.com/XezaYT/AEGIS-Releases/releases/tag/v1.0.0)

### Important Disclosures

1. **Unsigned Binaries & SmartScreen Warning**: The installer (`AEGIS-Setup-1.0.0-win-x64-unsigned.exe`) and portable ZIP archives are **unsigned**. Windows SmartScreen and Windows Defender may display an unknown-publisher warning before execution.
2. **SHA-256 Integrity Verification**: Official SHA-256 checksums are published in [`SHA256SUMS.txt`](./SHA256SUMS.txt) and [`release-manifest.json`](./release-manifest.json). Verify every downloaded binary before running it.
3. **Pending Physical Windows 11 Hardware Validation**: Automated Windows CI builds, unit tests, and unattended installer lifecycle checks passed on `windows-latest`, while interactive validation on physical Windows 11 hardware remains pending.
4. **No Independent Security Certification**: Publishing these binaries does not constitute a claim of independent security certification or third-party security audit endorsement.

---

## Verifying Downloads (Windows PowerShell)

Download the desired artifact and [`SHA256SUMS.txt`](./SHA256SUMS.txt) from the [v1.0.0 GitHub Release](https://github.com/XezaYT/AEGIS-Releases/releases/tag/v1.0.0), then check the file hash:

```powershell
Get-FileHash .\AEGIS-Setup-1.0.0-win-x64-unsigned.exe -Algorithm SHA256
```

Compare the output hash against [`SHA256SUMS.txt`](./SHA256SUMS.txt):

| Artifact | Signing Status | SHA-256 |
|---|---|---|
| `AEGIS-Setup-1.0.0-win-x64-unsigned.exe` | Unsigned | `6de4dbb1dbd9a1742f35fe0c0b4b1c14869156b372612dee97a39958088cf466` |
| `AEGIS-1.0.0-win-x64-portable-unsigned.zip` | Unsigned | `e6e27906cf11aca019c2f7cbcc0049d9142e1429eaff947181a1263aca26e6a4` |
| `AEGIS-1.0.0-win-x64-framework-dependent-unsigned.zip` | Unsigned | `a45ac897850c41933c93f26a26f390e2c3873f6ba57a7505d70c53278aa9ffe7` |

---

## Included Repository Documents

- [`RELEASE_NOTES_v1.0.0.md`](./RELEASE_NOTES_v1.0.0.md) — Release notes and disclosures for `v1.0.0`
- [`SHA256SUMS.txt`](./SHA256SUMS.txt) — Canonical SHA-256 checksums for all `v1.0.0` release files
- [`release-manifest.json`](./release-manifest.json) — Machine-readable release metadata (`version`, `architecture`, `commitSha`, `signed: false`)
- [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md) — Third-party open-source component licenses and attributions
