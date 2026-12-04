# Fee360 — downloads

Official public downloads for **Fee360**, offline school fee management software for Windows by [Advert360](https://advert360.co/software/fee360).

This repository contains **only** the compiled installers (attached to each [Release](../../releases)), release notes, installation instructions and checksums. It contains no source code.

## Download — choose the file for your Windows

Latest version: **0.6.2** → [Releases](../../releases/latest). Free three-day (72-hour) trial, no registration needed.

| Your Windows | Download this file | Status |
|---|---|---|
| Windows 11, 64-bit | `Fee360-Win11-x64-0.6.2.exe` | Verified release |
| Windows 10, 64-bit | `Fee360-Win10-x64-0.6.2.exe` | Compatibility preview |
| Windows 10, 32-bit | `Fee360-Win10-x86-0.6.2.exe` | Compatibility preview |
| Windows 8.1, 64-bit | `Fee360-Win81-x64-0.6.2.exe` | Compatibility preview |
| Windows 8.1, 32-bit | `Fee360-Win81-x86-0.6.2.exe` | Compatibility preview |
| Windows 8, 64-bit | `Fee360-Win8-x64-0.6.2.exe` | Compatibility preview |
| Windows 8, 32-bit | `Fee360-Win8-x86-0.6.2.exe` | Compatibility preview |
| Windows 7 SP1, 64-bit | `Fee360-Win7-x64-0.6.2.exe` | Compatibility preview |
| Windows 7 SP1, 32-bit | `Fee360-Win7-x86-0.6.2.exe` | Compatibility preview |

**Verified release** = tested on that Windows. **Compatibility preview** = the same program passed all tests on Windows 11, but the installer has not yet been tested on that Windows; please tell us about any problem.

To find your Windows: press **Windows key + R**, type `winver`, press Enter (version); Settings → System → About, or Control Panel → System, shows "System type" (64-bit or 32-bit). If you run the wrong file, it tells you which one to download and closes without changing anything. Not supported: Windows on ARM, Windows RT, Vista, XP, Windows 7 without SP1.

Windows 7, 8 and 8.1 no longer get Microsoft security updates, and the Fee360 edition for them uses an older engine without security fixes: use those PCs offline where you can and move to Windows 10 or 11 when you are able to.

## Check the file before installing

The installers are not code-signed, so Windows SmartScreen may show "Windows protected your PC". Before running a file, check that its SHA-256 checksum matches the line for that file in [`SHA256SUMS.txt`](SHA256SUMS.txt) and in the release notes:

```
certutil -hashfile Fee360-Win11-x64-0.6.2.exe SHA256
```

(Use the exact name of the file you downloaded. On Windows 10/11 you can also use PowerShell: `Get-FileHash .\Fee360-Win11-x64-0.6.2.exe -Algorithm SHA256`.)

Do not turn off Windows Defender, SmartScreen or your antivirus. If the checksum does not match, or you are unsure, do not run the file — contact us first.

## Help

- Installation guide: [INSTALL.md](INSTALL.md) · https://advert360.co/software/fee360/installation-guide
- Contact: WhatsApp +92 337 3335858 · info@advert360.co · https://advert360.co/contact

Licence terms: https://advert360.co/legal/software-licence-agreement · Privacy: https://advert360.co/legal/privacy-policy

© 2026 Advert360. Fee360 is proprietary software; downloading the trial does not grant a licence beyond the three-day trial.
