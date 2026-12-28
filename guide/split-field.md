[All tools](README.md) · [Data](README.md#data) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SplitField.png) Extract Text

Take the part of a value before or after a delimiter.

**GSI → Data → Text → Extract Text**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select items with a common label pattern and a writable text destination.

## Steps

1. Choose a source field and enter the delimiter.
2. Choose the first or last part and the target field.
3. Inspect the proposed values before applying.

## Example

| Source | Action | Last part | Section |
| --- | --- | --- | --- |
| AHU-07 | Extract Text | 07 | Data |

## Check your result

The destination holds the requested part of the label.

## What to watch for

Rows without the delimiter or with a blank result are skipped.

---

[← All tools](README.md) · [Find and Replace →](replace-text.md)
