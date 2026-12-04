Fee360 0.6.2 — 4 Dec 2026 · nine installers, one for each Windows version and processor type · free three-day (72-hour) trial, no registration needed

**Pick the file for your Windows** in the Downloads table below (press Windows key + R, type `winver` for the version; Settings → System → About or Control Panel → System shows 32-bit or 64-bit). If you run the wrong file it names the right one and closes without changing anything.

**Check before running:** `certutil -hashfile <file name> SHA256` must match the SHA-256 below and in `SHA256SUMS.txt`. The installers are not code-signed, so Windows SmartScreen may show "Windows protected your PC". Run a file only if its checksum matches. Do not turn off Windows security or your antivirus; if unsure, contact us first.

**Build status:** W01 (Windows 11 64-bit) is a **verified release**: it was tested on its own Windows. W02–W09 are **compatibility-preview builds**: the program inside them passed the same tests on Windows 11, but they have not yet been run on the Windows they are made for. They will be marked as verified once that testing is done. Please report any problem on those Windows to us.

## What's new
- Free trial is now **three days (72 hours)** for new installs. Trials started with 0.6.1 or earlier keep their 48 hours.
- Nine separate installers, one per Windows version and processor type (Windows 11, 10, 8.1, 8 and 7 SP1; 64-bit and 32-bit). Each refuses the wrong Windows before changing anything.
- The trial banner now shows the time left during the whole trial.
- More reliable printing: vouchers are made into a PDF only after the logo, signature, stamp and fonts are on the page; one print at a time; on Windows 7/8/8.1 a preview no longer disappears with a "Windows cannot find" message.
- Moving the PC clock back no longer gives extra trial time.

## Downloads
| ID | Windows | File | Size | SHA-256 | Build status | Test status |
|---|---|---|---|---|---|---|
| W01 | Windows 11 64-bit (x64) | `Fee360-Win11-x64-0.6.2.exe` | 128.2 MB | `66a070e8b18ff2c02164226d210857d674bc44da389aba628ada519bf13ae942` | **Verified release** | Build verified. Application verified on Windows 11 x64 (installed: all 62 app checks; upgrade; older versions refused; 100 consecutive print rounds). Static compatibility checked. Simulated installer checks passed. Actual target OS: VERIFIED (Windows 11 x64). Unsigned. |
| W02 | Windows 10 64-bit (x64) | `Fee360-Win10-x64-0.6.2.exe` | 128.2 MB | `88a881c35792e7b6725c37bd70a4dd59464f3c0c62731e6db4cf75b7c67ac776` | **Compatibility preview** | Build verified. Application verified on Windows 11 (same program as W01, byte-identical). Static compatibility checked. Simulated installer checks passed; refuses Windows 11 correctly. Actual target OS: PENDING (not yet run on Windows 10). |
| W03 | Windows 10 32-bit (x86) | `Fee360-Win10-x86-0.6.2.exe` | 107.3 MB | `c62ce4ec5a4325239b139b0255485170e069602598dae12857b40a6cb0feb30f` | **Compatibility preview** | Build verified. 32-bit application verified on 64-bit Windows 11 (installed test copy: all 62 app checks; 100 consecutive print rounds). Static compatibility checked. Simulated installer checks passed; refuses 64-bit Windows correctly. Actual target OS: PENDING (not yet run on 32-bit Windows 10). |
| W04 | Windows 8.1 64-bit (x64) | `Fee360-Win81-x64-0.6.2.exe` | 87.0 MB | `2dcbd925605e0b9bbf200bc7d2f6c2cee1879339745aede9ae9d9a7e7b3f0700` | **Compatibility preview** | Build verified. Application verified on Windows 11 (installed test copy: all 62 app checks; 100 consecutive print rounds). Static compatibility checked. Simulated installer checks passed; refuses Windows 11 correctly. Actual target OS: PENDING (not yet run on Windows 8.1). |
| W05 | Windows 8.1 32-bit (x86) | `Fee360-Win81-x86-0.6.2.exe` | 83.2 MB | `02d771b8d11d8f93c18c32604404e4b6a4dc7c479de38b5807873d1624111d67` | **Compatibility preview** | Build verified. 32-bit application verified on Windows 11 (installed test copy: all 62 app checks; 100 consecutive print rounds). Static compatibility checked. Simulated installer checks passed; refuses Windows 11 correctly. Actual target OS: PENDING (not yet run on Windows 8.1). |
| W06 | Windows 8 64-bit (x64) | `Fee360-Win8-x64-0.6.2.exe` | 87.0 MB | `c6e45f7b16c121dce705cfb6fff3a9bd73cad6ccb00744614941be4ce81a6532` | **Compatibility preview** | Build verified. Application verified on Windows 11 (same program as W04, byte-identical). Static compatibility checked. Simulated installer checks passed; refuses Windows 11 correctly. Actual target OS: PENDING (not yet run on Windows 8). |
| W07 | Windows 8 32-bit (x86) | `Fee360-Win8-x86-0.6.2.exe` | 83.2 MB | `f85cbdeb5a4bf122937f17d3be7cb08d9a319c6eb96cf911cf523a7e9c7eb74b` | **Compatibility preview** | Build verified. Application verified on Windows 11 (same program as W05, byte-identical). Static compatibility checked. Simulated installer checks passed; refuses Windows 11 correctly. Actual target OS: PENDING (not yet run on Windows 8). |
| W08 | Windows 7 SP1 64-bit (x64) | `Fee360-Win7-x64-0.6.2.exe` | 87.0 MB | `ff0cf46b5b42bd85b2a902e56a02a097ecc7a2a27f7d4259b4c5a62b2089409c` | **Compatibility preview** | Build verified. Application verified on Windows 11 (same program as W04, byte-identical). Static compatibility checked. Simulated installer checks passed; refuses Windows 11 correctly. Actual target OS: PENDING (not yet run on Windows 7 SP1). |
| W09 | Windows 7 SP1 32-bit (x86) | `Fee360-Win7-x86-0.6.2.exe` | 83.2 MB | `123625e36828a5e119351b8110edae3f03db2d65937716a01cabee850690ae7b` | **Compatibility preview** | Build verified. Application verified on Windows 11 (same program as W05, byte-identical). Static compatibility checked. Simulated installer checks passed; refuses Windows 11 correctly. Actual target OS: PENDING (not yet run on Windows 7 SP1). |

## Known limits
- Unsigned: Windows SmartScreen will warn.
- Windows 7/8/8.1 edition: unsupported old Windows and an older engine (Electron 22) without security fixes; use offline.
- W02–W09 are compatibility-preview builds: not yet tested on real Windows 10, 8.1, 8 or 7 PCs (see the build status column).

Also attached: `SHA256SUMS.txt`, `release-manifest.json` + `.sig` (file list signed by Advert360), `Fee360 User Guide.pdf`, `README - Install and verify.txt`, `THIRD_PARTY_NOTICES.txt`, `fee360-0.6.2-sbom.cdx.json`.

Installs over an earlier Fee360 version and keeps all school data (a safety backup is made first). Install guide: [INSTALL.md](https://github.com/omeraslam2024/fee360-downloads/blob/main/INSTALL.md) · Licence terms: https://advert360.co/legal/software-licence-agreement · Help: WhatsApp +92 337 3335858 · info@advert360.co · https://advert360.co/contact
