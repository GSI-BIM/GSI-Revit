# GSI for Revit

**31 free tools for Revit 2021–2026 on Windows.** Coordinate linked models, prepare MEP schedules, check ductwork and review project data on a single GSI ribbon tab.

[Download the Windows installer](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.2.0-preview.1/GSI-Revit-Setup.exe) · [Release notes](https://github.com/GSI-BIM/GSI-Revit/releases/tag/v0.2.0-preview.1) · [SHA-256 checksums](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.2.0-preview.1/SHA256SUMS.txt)

## Get started

1. Close Revit and run **GSI-Revit-Setup.exe**. Select your Revit versions and choose **Install / Update**. The installer includes the English guide and 25 shared parameters.
2. Start Revit. Enter your name and email in the GSI window, read the data use notice and choose **Register**. You can reopen this window from **GSI → Account**.
3. Open a test copy of a project. Choose **GSI → Mode → General**, select two detail lines and click **Line Length**. Check the total in metres.
4. Choose **User Guide** on the GSI tab to explore all 31 commands.

This preview is unsigned. Check the download against the published checksum and follow your organisation’s software policy. To remove the add-in, close Revit and run setup again.

## Tools

| Mode | What you can do |
| --- | --- |
| General | Manage links and worksets, export models, find linked IDs, measure lines, fill parameters, write floors and rooms, and review clashes. |
| HVAC | Propagate data along pipes, calculate quantities and duct thickness, describe ducts, place unions, fill schedule fields and number fire dampers and air terminals. |
| Plumbing / Fire | Standardise system names, calculate totals, set sort order and create MEP schedules. |
| Schedules + QA | Build schedules, import Excel ranges, renumber sheets, find elements, check open ends, audit GSI fields, reassign levels and measure insulation. |

## Registration and privacy

GSI checks access over HTTPS before each tool starts. An internet connection is required. One free registration covers the supported Revit versions in the same Windows profile. Windows protects the local key.

GSI-BIM stores your name, self-reported email, registration date, access status, a random registration ID and a hash of the key in a private database. No Revit model contents, project paths or hardware serial numbers are sent to the registration service. Choose **GSI → Account → Remove registration** before uninstalling to erase your active registration and local key. Uninstalling alone keeps your registration.

[Access and privacy details](https://gsi-revit-access.gushchinsi07.chatgpt.site/) · [English user guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.2.0-preview.1/Guide.html) · [GSI shared parameters](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.2.0-preview.1/GSI_SharedParameters.txt)

## Before using a live project

- The calculations use metric units. Review estimating factors against your project specification.
- NWC export needs the matching exporter. Unions at Levels needs a compatible union family.
- Numbering registers are local to each user. Assign one operator per shared project.
- Review completed batches before saving if you cancel an operation. Reloading links may clear undo history.

## Support

Use [Issues](https://github.com/GSI-BIM/GSI-Revit/issues) for reproducible technical problems. Include your Revit year, GSI version, command and steps to reproduce. Issues are public. Keep email addresses, registration keys, logs, client information and model files private.

This repository is the distribution page. GitHub’s automatic source archives contain the public documentation. The add-in is distributed as a compiled installer.
