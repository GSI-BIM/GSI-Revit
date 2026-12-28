# GSI for Revit

**494 free tools for Revit 2021–2026 on Windows.** Switch between 22 sections on one GSI tab. Search by task in English or Russian with **Ask GSI** or hold **Shift** and click a tool to read its instructions.

[Download the Windows installer](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/GSI-Revit-Setup.exe) · [Preview release notes](https://github.com/GSI-BIM/GSI-Revit/releases/tag/v0.4.7-lab.4) · [Checksums](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/SHA256SUMS.txt)

## Try a coordination check

Suppose Level 02 is at 3,000 mm in your model. The same level in the architect’s link lands at 3,020 mm. **Compare Link Levels** reports a difference of +20 mm after applying the link transform.

1. Open a copy of your project with an upright Revit link loaded.
2. On the GSI tab, select **Manage**, then **Revit links** and [Compare Link Levels](guide/link-levels.md).
3. Choose the link instance. Review the differences and missing names, then export the results if you need to share them.

## Pick a task

| I want to… | Tool |
| --- | --- |
| Find every sheet that uses a particular legend or schedule | [Where Placed](guide/where-placed.md) |
| Mark doors from room numbers while keeping existing marks | [Door Marks by Room](guide/door-by-room.md) |
| Trace a route between two connected pipe or duct runs | [Route Between](guide/route-between.md) |
| Add up the lengths of selected model or detail lines | [Line Length](guide/line-length.md) |
| Find a command using my own words | [Ask GSI](guide/ask-gsi.md) |

[Browse the English user guide](guide/README.md) · [Download the offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html) · [Download the shared parameters](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/GSI_SharedParameters.txt)

## Install and update

This public preview is free to use. The Windows installer is unsigned. On a managed workstation, check with your BIM or IT lead before installing.

1. Download the installer above and check its SHA-256 hash against [SHA256SUMS.txt](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/SHA256SUMS.txt). The installer is a release asset. The ZIP and TAR source archives contain the public documentation only.
2. Close Revit, run **GSI-Revit-Setup.exe**, choose your installed Revit years and select **Install / Update**. The package includes the English guide and 25 shared parameters.
3. Restart Revit. Open a test project and look for the **GSI** tab. To verify a simple calculation, draw two detail lines of 2 m and 3 m, select both and run **Model → Measure → Line Length**. Expect 5 m.

Run the installer again with Revit closed to update or remove the add-in. Use a copy of your project until you have verified the relevant workflows. Review changes before saving. Calculations use metric units. NWC export requires the corresponding exporter.

## Free registration and privacy

Register once with your name and email when you start your first project tool. Registration applies to supported Revit versions on the same Windows profile. Each project command requires an internet connection. The guide works offline.

The registration service checks a library checksum for the current release and signs each approval. It stores your name, self-reported email, registration date, access status, a random registration ID and a hash of the registration key. It does not receive model contents, project paths or hardware serial numbers. Windows protects the local key. Ask GSI searches locally.

To delete your active registration, choose **GSI → Start → Account → Remove registration** before uninstalling. Uninstalling alone keeps it. [Registration and privacy details](https://gsi-revit-access.gushchinsi07.chatgpt.site/)

## Feedback

[Report an issue](https://github.com/GSI-BIM/GSI-Revit/issues) with the Revit year, GSI version, command and steps to reproduce. Issues are public. Please keep email addresses, registration keys, private project information, logs and models out of your report.

GSI Draft Serif is adapted from [Source Serif 4](https://github.com/adobe-fonts/source-serif). The offline guide includes the SIL Open Font License.
