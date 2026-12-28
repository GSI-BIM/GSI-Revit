[All tools](README.md) · [Data](README.md#data) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/ExportText.png) Export Text

Export one writable instance field for editing in a spreadsheet.

**GSI → Data → Exchange → Export Text**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select instances and choose a private location for the CSV.

## Steps

1. Choose the text field to edit.
2. Save the UTF-8 CSV and open its columns as text.
3. Edit only NewValue and preserve the other columns.

## Example

| Original | Action | NewValue | Section |
| --- | --- | --- | --- |
| Lobby | Export Text | Main lobby | Data |

## Check your result

Each row contains a project key, element key, parameter and original value.

## What to watch for

Protect IDs and leading zeros. Keep the file private and do not change the headers.

---

[← All tools](README.md) · [Import Text →](import-text.md)
