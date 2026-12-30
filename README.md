# GSI for Revit

**Preview 0.4.9** · 494 free tools · Revit 2021–2026 · Windows

[Download the Windows installer](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.9/GSI-Revit-Setup.exe) · [SHA-256 checksums](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.9/SHA256SUMS.txt) · [Release notes](https://github.com/GSI-BIM/GSI-Revit/releases/tag/v0.4.9) · [User guide](guide/README.md)

GSI brings model checks, data editing, engineering calculations and drawing tools together on one Revit tab. Switch between 22 sections or use **Ask GSI** to find a command. Hold **Shift** and click a tool to read the instructions without running it.

## Install or upgrade

**Already on 0.4.8?** Open **GSI → Start → Updates** and select **Download update**. Wait for **On exit**, save your work and close all Revit windows. [How updates work](guide/reference.md#updates-and-repair)

**New to GSI or using 0.4.7 or earlier?** Install 0.4.9 manually. Future updates will be available in Revit.

1. Download **GSI-Revit-Setup.exe** and **SHA256SUMS.txt** above. The Windows installer is unsigned. In the download folder, run the following command in PowerShell. Compare the full hash with the entry for the installer. If they differ, stop.

   ```powershell
   Get-FileHash -Algorithm SHA256 .\GSI-Revit-Setup.exe
   ```

2. Close all Revit windows. Run the installer, select your Revit years and choose **Install / Update**. The package includes an offline guide and 25 shared parameters.
3. Restart Revit and open a test copy of a project. Find **GSI** on the ribbon. If Revit has reached its tab limit, look on **Add-Ins**.
4. Register for free with your name and email when you first run a project tool. One registration covers the supported Revit years in your Windows profile. Project tools require an internet connection to check access. The guide works offline.

## Pick a language

On **GSI → Start**, open **Language** next to the section selector. Each language appears with its country flag.

🇬🇧 English · 🇷🇺 Русский · 🇩🇪 Deutsch · 🇦🇪 العربية

Ribbon labels and short tooltips change immediately. Parameter names, detailed descriptions and the full guide remain in English. **Ask GSI** accepts command names in the selected language and free-form questions in English or Russian.

[Language settings](guide/languages.md) · [Button names in all four languages](guide/button-index.md)

## Try a tool

| Task | Command |
| --- | --- |
| Add up the lengths of selected model or detail lines | [Line Length](guide/line-length.md) |
| Compare host and linked levels by elevation | [Compare Link Levels](guide/link-levels.md) |
| Locate a legend or schedule on sheets | [Where Placed](guide/where-placed.md) |
| Number doors using room numbers | [Door Marks by Room](guide/door-by-room.md) |
| Trace a route between connected pipes or ducts | [Route Between](guide/route-between.md) |

For a quick check, draw two detail lines measuring 2 m and 3 m. Select both and run **GSI → Model → Measure → Line Length**. The total should be 5 m. Calculations use metric units. Review edits before saving. NWC export requires the corresponding exporter.

[Browse all 494 tools](guide/README.md#find-a-section) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.9/Guide.html) · [Shared parameters](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.9/GSI_SharedParameters.txt)

## Get future updates

GSI checks for releases in the background when Revit starts, without opening a window. Select **Start → Updates** to see the version and changes. Choose **Download update**. Keep Revit open until the button reads **On exit**. Save your work and close all Revit windows when convenient. GSI installs the update and keeps your registration and settings.

If verification fails, GSI keeps or restores the previous version. A release marked **Update required** must be installed before you can run project tools. [Update and repair instructions](guide/reference.md#updates-and-repair)

## Privacy and support

[Ask GSI](guide/ask-gsi.md) searches locally. The registration service keeps your registration details private. It receives no project files, paths or hardware serial numbers. To remove your registration, choose **Start → Account → Remove registration** while online before uninstalling. Uninstalling alone keeps the registration.

[Access and privacy](guide/reference.md#access-and-privacy) · [Registration notice](https://gsi-revit-access.gushchinsi07.chatgpt.site/)

[Report an issue](https://github.com/GSI-BIM/GSI-Revit/issues) with your Revit year, GSI version, command and steps to reproduce. Issues are public. Omit personal details, keys, logs and project files.

GSI Draft Serif is adapted from [Source Serif 4](https://github.com/adobe-fonts/source-serif). The offline guide includes the SIL Open Font License.
