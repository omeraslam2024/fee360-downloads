Fee360 0.6.4 — 10 Dec 2026 · WhatsApp consent for many guardians at once, voucher PDF check · nine installers, one for each Windows version and processor type · free three-day (72-hour) trial, no registration needed

**Pick the file for your Windows** in the Downloads table below (press Windows key + R, type `winver` for the version; Settings → System → About or Control Panel → System shows 32-bit or 64-bit). If you run the wrong file it names the right one and closes without changing anything.

**Check before running:** `certutil -hashfile <file name> SHA256` must match the SHA-256 below and in `SHA256SUMS.txt`. The installers are not code-signed, so Windows SmartScreen may show "Windows protected your PC". Run a file only if its checksum matches. Do not turn off Windows security or your antivirus; if unsure, contact us first.

**Build status:** W01 (Windows 11 64-bit) is a **verified release**: it was tested on its own Windows. W02–W09 are **compatibility-preview builds**: the program inside them passed the same tests on Windows 11, but they have not yet been run on the Windows they are made for. They will be marked as verified once that testing is done. Please report any problem on those Windows to us.

## What's new
- **WhatsApp consent for many guardians at once (Reminders):** every row has a tick box. **Select all without consent** ticks every guardian in the list whose consent is not recorded yet; the box in the header ticks everyone in the list. Then **WhatsApp consent…** records consent (how, and an optional reference) for all ticked guardians in one step. You can still record consent one guardian at a time.
- **Opt-outs are protected:** guardians who opted out cannot be ticked, so a bulk "agreed" can never undo an opt-out (change it on the student record). Rows hidden by a filter are never included.
- **Voucher PDF with WhatsApp Business API reminders:** with **Attach the voucher PDF to reminders** ticked (Integrations) and reminder templates that have a **Document** header in Meta, each reminder carries the student's own voucher PDF.
- **Check templates** now shows each template's header and warns in red when it does not match how Fee360 sends it (for example "No Document header: Meta will refuse reminders with the voucher PDF").
- New guide attached to this release: **Fee360 WhatsApp API Setup Manual.pdf** (16 pages, with screenshots). User Guide updated.
- Everything from 0.6.3 is kept: promote students, Delete student, Delete class, three-day (72-hour) trial, nine per-Windows installers.

## Downloads
| ID | Windows | File | Size | SHA-256 | Build status | Test status |
|---|---|---|---|---|---|---|
| W01 | Windows 11 64-bit (x64) | `Fee360-Win11-x64-0.6.4.exe` | 128.2 MB | `5178cc2db8e2b4ce9d13a5e4797bcfed7ec809e91148310b1edb5359a8f5b389` | **Verified release** | Build verified. Application verified on Windows 11 x64 (installed test copy: all 73 app checks). Upgrade from 0.6.3 keeps data and trial; bulk WhatsApp consent works on the upgraded data; older version refused. Actual target OS: VERIFIED (Windows 11 x64). Unsigned. |
| W02 | Windows 10 64-bit (x64) | `Fee360-Win10-x64-0.6.4.exe` | 128.2 MB | `5c0f66ab77e057c29c045dad71f72124aca827366c62778b8f8aa40219f7fbf6` | **Compatibility preview** | Build verified. Same program as W01 (byte-identical), verified on Windows 11. Refuses Windows 11 correctly. Actual target OS: PENDING (not yet run on Windows 10). |
| W03 | Windows 10 32-bit (x86) | `Fee360-Win10-x86-0.6.4.exe` | 107.3 MB | `00b665588cd5bb9a12f44823d5ec259ad9aac61d58a7aadfec8699db411c8d21` | **Compatibility preview** | Build verified. 32-bit program verified on 64-bit Windows 11 (installed test copy: all 73 app checks). Refuses 64-bit Windows correctly. Actual target OS: PENDING (not yet run on 32-bit Windows 10). |
| W04 | Windows 8.1 64-bit (x64) | `Fee360-Win81-x64-0.6.4.exe` | 87.0 MB | `01a06ff28155e53569e839f4759e550f4d96904ac1c6a7d1cc390f8480da2118` | **Compatibility preview** | Build verified. Program verified on Windows 11 (installed test copy: all 73 app checks). Refuses Windows 11 correctly. Actual target OS: PENDING (not yet run on Windows 8.1). |
| W05 | Windows 8.1 32-bit (x86) | `Fee360-Win81-x86-0.6.4.exe` | 83.2 MB | `f4106b9a7cdd50f0a034e242dc73bc3938b230a60d64b763e5fafefddc04e3b3` | **Compatibility preview** | Build verified. 32-bit program verified on Windows 11 (installed test copy: all 73 app checks). Refuses Windows 11 correctly. Actual target OS: PENDING (not yet run on Windows 8.1). |
| W06 | Windows 8 64-bit (x64) | `Fee360-Win8-x64-0.6.4.exe` | 87.0 MB | `7457bcd67977c2a351b0727fb2c2773112b1df1f3373b95ee537bf2113ba95ae` | **Compatibility preview** | Build verified. Same program as W04 (byte-identical), verified on Windows 11. Refuses Windows 11 correctly. Actual target OS: PENDING (not yet run on Windows 8). |
| W07 | Windows 8 32-bit (x86) | `Fee360-Win8-x86-0.6.4.exe` | 83.2 MB | `3f97150dec03fb272e83b3d6d687266b447417155621044d780448dcba5c3b45` | **Compatibility preview** | Build verified. Same program as W05 (byte-identical), verified on Windows 11. Refuses Windows 11 correctly. Actual target OS: PENDING (not yet run on Windows 8). |
| W08 | Windows 7 SP1 64-bit (x64) | `Fee360-Win7-x64-0.6.4.exe` | 87.0 MB | `c82c5895e34e04dd2d51de73eab6a2b25bd1f3ead80ea32d9aa7197efd937926` | **Compatibility preview** | Build verified. Same program as W04 (byte-identical), verified on Windows 11. Refuses Windows 11 correctly. Actual target OS: PENDING (not yet run on Windows 7 SP1). |
| W09 | Windows 7 SP1 32-bit (x86) | `Fee360-Win7-x86-0.6.4.exe` | 83.2 MB | `1a9e71daf87a4df6f6bf60521fdff72d04d0558aa655e7894d75ad9167a6da38` | **Compatibility preview** | Build verified. Same program as W05 (byte-identical), verified on Windows 11. Refuses Windows 11 correctly. Actual target OS: PENDING (not yet run on Windows 7 SP1). |

## Known limits
- Unsigned: Windows SmartScreen will warn.
- Windows 7/8/8.1 edition: unsupported old Windows and an older engine (Electron 22) without security fixes; use offline.
- W02–W09 are compatibility-preview builds: not yet tested on real Windows 10, 8.1, 8 or 7 PCs (see the build status column).
- The WhatsApp Business API features were tested with a stand-in for Meta, not a real Meta account. Meta must approve reminder templates with a Document header before the voucher PDF can be sent.

Also attached: `SHA256SUMS.txt`, `release-manifest.json` + `.sig` (file list signed by Advert360), `Fee360 User Guide.pdf`, `Fee360 WhatsApp API Setup Manual.pdf`, `README - Install and verify.txt`, `THIRD_PARTY_NOTICES.txt`, `fee360-0.6.4-sbom.cdx.json`.

Installs over an earlier Fee360 version and keeps all school data (a safety backup is made first). Install guide: [INSTALL.md](https://github.com/omeraslam2024/fee360-downloads/blob/main/INSTALL.md) · Licence terms: https://advert360.co/legal/software-licence-agreement · Help: WhatsApp +92 337 3335858 · info@advert360.co · https://advert360.co/contact
