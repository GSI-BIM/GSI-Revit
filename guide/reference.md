[← All tools](README.md)

# Shared parameters and settings

[Download the 25 shared parameters](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.9/GSI_SharedParameters.txt) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.9/Guide.html)

GSI reads its bundled GSI_SharedParameters.txt file and restores the previous Revit shared parameter path. Keep the names and GUIDs together. Commands bind the fields they need. GSI_Room, GSI_Level and GSI_AirTerminalType are reserved for templates or future workflows.

| Parameter | Type | Purpose |
| --- | --- | --- |
| `GSI_AirTerminalNumber` | Text | Assigned air terminal identifier. |
| `GSI_AirTerminalType` | Text | Air terminal type code. |
| `GSI_DamperNumber` | Text | Assigned fire or smoke damper identifier. |
| `GSI_DamperType` | Text | Fire or smoke damper type code. |
| `GSI_Description` | Text | Product description and technical information. |
| `GSI_DuctWallOverride` | Length | Optional positive system override for duct wall thickness. |
| `GSI_DuctWallThickness` | Length | Calculated sheet thickness for rigid ductwork and fittings. |
| `GSI_ElementId` | Text | Revit element ID stored as text. |
| `GSI_Floor` | Text | Floor label determined from the bottom elevation. |
| `GSI_ItemNumber` | Text | Item position in a schedule. |
| `GSI_LeakageClass` | Text | Air leakage class of a duct system. |
| `GSI_Level` | Text | Level label. |
| `GSI_Manufacturer` | Text | Manufacturer or supplier. |
| `GSI_Mark` | Text | Type or catalogue reference. |
| `GSI_Mass` | Text | Mass per unit with an optional unit label. |
| `GSI_Notes` | Text | Additional schedule notes. |
| `GSI_ProductCode` | Text | Manufacturer product code. |
| `GSI_Quantity` | Number | Calculated amount including the selected allowance. |
| `GSI_Room` | Text | Room label. |
| `GSI_RoomName` | Text | Name of the room in the linked architectural model. |
| `GSI_RoomNumber` | Text | Number of the room containing the element. |
| `GSI_RoomType` | Text | Room use or classification. |
| `GSI_SortOrder` | Number | Numeric sort key for schedule groups. |
| `GSI_SystemName` | Text | Normalized system name. |
| `GSI_Unit` | Text | Unit used for the scheduled quantity. |

## Files and project settings

### Before editing

Start with a test copy and check write access. Review completed batches before saving or synchronising a cancelled operation. Calculations use metric units. Verify allowance factors and duct sizing rules against your project specification.

### Local settings

GSI keeps preferences, numbering registers, export lists, rules and logs on this computer. Logs can contain project and user details. Review them before sharing. Choose one person to manage numbering on a shared project and back up the local registers.

### Clash reports

For Navisworks HTML, include the element ID and model path for both sides. For CSV or XLSX, use the following headers with current model names and numeric Revit IDs. The Floor column is optional.

`Test Name,Clash,Status,id1,Category1,Model1,Elevation1,id2,Category2,Model2,Elevation2,Floor`

### Shared clash review

Journals are personal by default. For team access, set the Windows environment variable GSI_CLASH_JOURNALS to the same trusted, writable absolute folder on each workstation. Restart Revit.

### Export workbooks

In Export Models, choose Create Excel. Keep the worksheet name Models and the first three columns Export, Source RVT and Save to. Use Yes or No in Export. Save and close the workbook before reloading it in GSI.

### Updates and repair

If you use 0.4.8, follow the steps below to get 0.4.9 from Revit. If you use 0.4.7 or earlier, [install 0.4.9 manually](../README.md#install-or-upgrade) to get the built-in updater.

GSI checks for new releases in the background at startup. Open **GSI → Start → Updates** to review the version and changes. Choose **Download update** to start the download in the background. Keep Revit open until the button reads **On exit**. Save your work and close all Revit windows. The update installs automatically and keeps your registration and settings.

If a download or verification fails, the previous version stays installed or is restored. Check your connection and try again. If the button reads **Update required**, install the update before running project tools.


Run Install / Update with Revit closed to restore a missing shared parameter file or guide. Use the same installer to remove the add-in for selected years. Settings and registration are kept unless you remove them separately.

## Access and privacy

### Online verification

On your first project command or when you open Account, enter your name and email and accept the notice to register for free. GSI checks access before starting each project tool. If verification fails, restore connectivity and choose Account → Retry. A running transaction can finish. The guide works offline.

### Private registration

GSI-BIM stores your name, self-reported email, registration time, access status, random registration ID and key hash in a private database. GSI sends no project files, model names, project paths or hardware serial numbers to this service. Windows protects the key for the current Windows profile across supported Revit versions on this computer.

### Removal

While online, choose GSI → Start → Account → Remove registration and confirm to delete your active registration and local key before uninstalling. Uninstalling by itself preserves the key and settings.

[Registration and privacy details](https://gsi-revit-access.gushchinsi07.chatgpt.site/)
