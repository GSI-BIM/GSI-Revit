[All tools](README.md) · [Data](README.md#data) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/ImportText.png) Import Text

Review and apply edits from the matching Export Text table.

**GSI → Data → Exchange → Import Text**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the source project and close the UTF-8 CSV in your spreadsheet editor.

## Steps

1. Open the edited Export Text CSV.
2. Compare current and proposed values for the listed IDs.
3. Apply selected rows and verify the count.

## Example

| Current | Action | Proposed | Section |
| --- | --- | --- | --- |
| Lobby | Import Text | Main lobby | Data |

## Check your result

Only checked changes are written to their original instance field.

## What to watch for

The current Revit selection does not limit import. Missing or stale rows are skipped. Duplicate rows stop the import.

---

[← All tools](README.md) · [Schedule Builder →](schedule-builder.md)
