# GSI for Revit

**181 free tools for Revit 2021–2026 on Windows**. The 0.4 preview adds 100 commands across four new tabs. The six existing tabs keep their layout.

[Download the Windows installer](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.0-preview.1/GSI-Revit-Setup.exe) · [Release notes](https://github.com/GSI-BIM/GSI-Revit/releases/tag/v0.4.0-preview.1) · [SHA-256 checksums](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.0-preview.1/SHA256SUMS.txt)

## Where to find a tool

| Ribbon tab | Tasks |
| --- | --- |
| GSI Model | Open the guide, manage your account, load links, export models, save a selection for the session, trace connections and find hosts. |
| GSI MEP | Work with HVAC, ductwork, equipment and plumbing. Each panel sets the discipline for its own commands. |
| GSI Data | Fill parameters, join or extract text, number by position, compare values, edit a text field with CSV and build schedules. |
| GSI Views | Create plans by level, duplicate and rename views, apply templates, match filters or crops and focus on selected items in 3D. |
| GSI Sheets | Create sheets from views, renumber them, align viewports, repeat legends or schedules, change title blocks and check the issue set. |
| GSI QA | Review warnings and clashes, find repeated marks and dimension overrides, inspect rooms, check MEP systems and review pipe slopes. |
| GSI Building | Summarise rooms, number doors by room, inspect wall layers, review grid spacing and total material quantities. |
| GSI Systems | Follow connected runs, identify loops, inspect connector gaps, total lengths by system and place insulation. |
| GSI Detail | Align text and tags, check dimensions, find overlapping detail lines and control per-view graphics. |
| GSI Manage | Review family and workset usage, check required fields, compare linked levels and manage selection filters. |

The same operation in two discipline panels counts once. The guide, account controls and menu headings are separate from the 181 tools.

## Start with the four new tabs

Each new tab contains five panels of five tools. The 100 additions include 68 inspection and reporting tools and 32 commands with a change preview. Use **Shift + click** for instructions before starting. If Revit reaches its custom tab limit, look for the remaining GSI panels on **Add-Ins**.

- Select two connected duct runs and choose **GSI Systems → Routes → Route Between**. The result follows the fewest connections. It does not calculate hydraulic resistance.
- In **GSI Building → Openings → Door Marks by Room**, choose a phase and a room side. Check the proposed marks before approving any changes.
- In a drafting view choose **GSI Detail → Linework → Endpoint Gaps** to inspect small breaks between line ends.
- In **GSI Manage → Revit links → Compare Link Levels**, choose a loaded link. Review same-name levels and the difference between the transformed link elevation and the host elevation.

## Try it on a copy

1. Close Revit and run **GSI-Revit-Setup.exe**. Select your Revit years and choose **Install / Update**. The installer includes the English guide and 25 shared parameters.
2. Open a test project. Go to **GSI Model → Measure**. Hold **Shift** and click **Line Length** for the instructions. Help works offline.
3. Draw two detail lines, one 2 m long and one 3 m long. Select them and click **Line Length** normally. The first project command asks for a name, an email address and consent if this Windows profile has no registration. A registered profile is checked automatically. Look for a total of **5.0 m**.
4. Try **GSI Views → Duplicate Views** and review the proposed names. Apply one row and check the result in the Project Browser.

For help with another command, hold **Shift** and click it. Press **F1** over a ribbon button to open the matching browser page. Open **GSI Model → Start → User Guide** to search all 189 topics, including the new tools. Try **Ctrl+F** and enter `GSI_Floor`.

[Browse by tab](guide/README.md) · [Line Length](guide/line-length.md) · [Download the offline reference](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.0-preview.1/Guide.html)

This preview is unsigned. Verify the download against the published checksum. Automated checks cover the packaged files. Model operations still need testing inside Revit. Run setup again with Revit closed to update or remove selected years.

## Registration and privacy

GSI checks access over HTTPS before each tool starts. An internet connection is required. One free registration covers the supported Revit versions in the same Windows profile. Windows protects the local key.

GSI-BIM stores your name, self-reported email, registration date, access status, a random registration ID and a hash of the key in a private database. No Revit model contents, project paths or hardware serial numbers are sent to the registration service. Choose **GSI Model → Start → Account → Remove registration** before uninstalling to erase your active registration and local key. Uninstalling alone keeps your registration.

[Access and privacy details](https://gsi-revit-access.gushchinsi07.chatgpt.site/) · [English user guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.0-preview.1/Guide.html) · [GSI shared parameters](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.0-preview.1/GSI_SharedParameters.txt)

## Editing data

Review the **Current** and **Proposed** values and select the rows to apply. For CSV exchange, export one editable instance text field. Keep the ID columns as text, edit **NewValue** only and use UTF-8. Import checks the project and skips stale rows. Copies can share identifiers, so confirm the project and rows before applying changes. Aligned group parameters are excluded from these text edits.

GSI Draft Serif is a customised version of [Source Serif 4](https://github.com/adobe-fonts/source-serif). The embedded font is distributed under the SIL Open Font License, included in the offline reference.

## Before using a live project

- The calculations use metric units. Review estimating factors against your project specification.
- NWC export needs the matching exporter. Unions at Levels needs a compatible union family.
- Numbering registers are local to each user. Assign one operator per shared project.
- Review completed batches before saving if you cancel an operation. Reloading links may clear undo history.

## Support

Use [Issues](https://github.com/GSI-BIM/GSI-Revit/issues) for reproducible technical problems. Include your Revit year, GSI version, command and steps to reproduce. Issues are public. Keep email addresses, registration keys, logs, client information and model files private.

This repository is the distribution page. GitHub’s automatic source archives contain the public documentation. The add-in is distributed as a compiled installer.
