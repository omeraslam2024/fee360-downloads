Fee360 0.6.3 — 5 Dec 2026 · promote students, delete students and classes · nine installers, one for each Windows version and processor type · free three-day (72-hour) trial, no registration needed

**Pick the file for your Windows** in the Downloads table below (press Windows key + R, type `winver` for the version; Settings → System → About or Control Panel → System shows 32-bit or 64-bit). If you run the wrong file it names the right one and closes without changing anything.

**Check before running:** `certutil -hashfile <file name> SHA256` must match the SHA-256 below and in `SHA256SUMS.txt`. The installers are not code-signed, so Windows SmartScreen may show "Windows protected your PC". Run a file only if its checksum matches. Do not turn off Windows security or your antivirus; if unsure, contact us first.

**Build status:** W01 (Windows 11 64-bit) is a **verified release**: it was tested on its own Windows. W02–W09 are **compatibility-preview builds**: the program inside them passed the same tests on Windows 11, but they have not yet been run on the Windows they are made for. They will be marked as verified once that testing is done. Please report any problem on those Windows to us.

## What's new
- **Promote students:** tick students → **Promote / move class** (choose the new class and section). At the end of the school year, **Year-end promotion** moves every class up one class at once; the last class graduates and any class can stay. Fee360 warns if year-end promotion was already done.
- **Delete student:** one student (open the student → **Delete student**) or many at once (tick them → **Delete students**), confirmed with the Administrator's password. A student who already has vouchers or payments leaves every list, but the money records stay in Reports; they appear under **Deleted (fee history kept)** and can be restored.
- **Delete class:** Fee Structure → **Delete** next to the class. Refused while the class still has current students.
- **Select all … in this list** ticks every student in the filtered list (for example a whole class), not only the 50 on screen.
- Promote and delete are for the **Administrator** only. A backup is made automatically before every delete and promotion.
- Everything from 0.6.2 is kept: three-day (72-hour) trial, nine per-Windows installers, reliable printing.

## Downloads
| ID | Windows | File | Size | SHA-256 | Build status | Test status |
|---|---|---|---|---|---|---|
| W01 | Windows 11 64-bit (x64) | `Fee360-Win11-x64-0.6.3.exe` | 128.2 MB | `8f062b6ce524e0fd31c3f7185872d2b4cea9c64807ff052bd66a52f9e850b197` | **Verified release** | Build verified. Application verified on Windows 11 x64 (installed: all 73 app checks, including the new promote and delete checks; upgrade from 0.6.2 keeps data and trial; older versions refused). Actual target OS: VERIFIED (Windows 11 x64). Unsigned. |
| W02 | Windows 10 64-bit (x64) | `Fee360-Win10-x64-0.6.3.exe` | 128.2 MB | `bd519eea8c15d6e13ca42e99692b99a2491304f20f2a76177fd09f1b7eb80a42` | **Compatibility preview** | Build verified. Application verified on Windows 11 (same program as W01, byte-identical). Refuses Windows 11 correctly. Actual target OS: PENDING (not yet run on Windows 10). |
| W03 | Windows 10 32-bit (x86) | `Fee360-Win10-x86-0.6.3.exe` | 107.3 MB | `278d6350168a407fd5783ba354dc8ee0c643a2ece455eec4de76d88eab509298` | **Compatibility preview** | Build verified. 32-bit application verified on 64-bit Windows 11 (installed test copy: all 73 app checks). Refuses 64-bit Windows correctly. Actual target OS: PENDING (not yet run on 32-bit Windows 10). |
| W04 | Windows 8.1 64-bit (x64) | `Fee360-Win81-x64-0.6.3.exe` | 87.0 MB | `aa22197e2c79313d878e7732f69fdce6246ea3dfb8db320c971a245721debeaa` | **Compatibility preview** | Build verified. Application verified on Windows 11 (installed test copy: all 73 app checks). Refuses Windows 11 correctly. Actual target OS: PENDING (not yet run on Windows 8.1). |
| W05 | Windows 8.1 32-bit (x86) | `Fee360-Win81-x86-0.6.3.exe` | 83.2 MB | `e44af5c0d251d3c26510df5b4bb556434463cef31871181d1c152476443d1ca6` | **Compatibility preview** | Build verified. 32-bit application verified on Windows 11 (installed test copy: all 73 app checks). Refuses Windows 11 correctly. Actual target OS: PENDING (not yet run on Windows 8.1). |
| W06 | Windows 8 64-bit (x64) | `Fee360-Win8-x64-0.6.3.exe` | 87.0 MB | `6d8b4818c9af06485c3d5ad9323a2b6e5817898c2a91a01ced0d2f2e45c18983` | **Compatibility preview** | Build verified. Application verified on Windows 11 (same program as W04, byte-identical). Refuses Windows 11 correctly. Actual target OS: PENDING (not yet run on Windows 8). |
| W07 | Windows 8 32-bit (x86) | `Fee360-Win8-x86-0.6.3.exe` | 83.2 MB | `f1ee3b807067ffd4a4b0bc9c3e7d447337cc24df07ee86c68e5dd95ce5018f2b` | **Compatibility preview** | Build verified. Application verified on Windows 11 (same program as W05, byte-identical). Refuses Windows 11 correctly. Actual target OS: PENDING (not yet run on Windows 8). |
| W08 | Windows 7 SP1 64-bit (x64) | `Fee360-Win7-x64-0.6.3.exe` | 87.0 MB | `318c823c96b2444dbfedd278a85215e9e267dcafd18b6cdce6f13f4b2bbf4ba1` | **Compatibility preview** | Build verified. Application verified on Windows 11 (same program as W04, byte-identical). Refuses Windows 11 correctly. Actual target OS: PENDING (not yet run on Windows 7 SP1). |
| W09 | Windows 7 SP1 32-bit (x86) | `Fee360-Win7-x86-0.6.3.exe` | 83.2 MB | `0c4290db90854672e3107df06663295cff6669bb96d066f56ad746df24b42054` | **Compatibility preview** | Build verified. Application verified on Windows 11 (same program as W05, byte-identical). Refuses Windows 11 correctly. Actual target OS: PENDING (not yet run on Windows 7 SP1). |

## Known limits
- Unsigned: Windows SmartScreen will warn.
- Windows 7/8/8.1 edition: unsupported old Windows and an older engine (Electron 22) without security fixes; use offline.
- W02–W09 are compatibility-preview builds: not yet tested on real Windows 10, 8.1, 8 or 7 PCs (see the build status column).

Also attached: `SHA256SUMS.txt`, `release-manifest.json` + `.sig` (file list signed by Advert360), `Fee360 User Guide.pdf`, `README - Install and verify.txt`, `THIRD_PARTY_NOTICES.txt`, `fee360-0.6.3-sbom.cdx.json`.

Installs over an earlier Fee360 version and keeps all school data (a safety backup is made first). Install guide: [INSTALL.md](https://github.com/omeraslam2024/fee360-downloads/blob/main/INSTALL.md) · Licence terms: https://advert360.co/legal/software-licence-agreement · Help: WhatsApp +92 337 3335858 · info@advert360.co · https://advert360.co/contact
