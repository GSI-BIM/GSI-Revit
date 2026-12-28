[All tools](README.md) · [Issue](README.md#issue) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/DetailSequence.png) Detail Numbers

Renumber viewport details left to right in rows from the top of one sheet.

**GSI → Issue → Viewports → Detail Numbers**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use a sheet with placed views and check any references that use the detail numbers.

## Steps

1. Choose the sheet and enter a positive first number.
2. Review the proposed numbers. Centres within 10 mm below the top of a row share that row.
3. Click Apply for the selected rows. An unchanged number cannot be reused.

## Example

| Start | Action | Next detail | Section |
| --- | --- | --- | --- |
| 5 | Detail Numbers | 6 | Issue |

## Check your result

The chosen viewports take their proposed detail numbers in a single batch.

## What to watch for

The order uses viewport centres, excluding labels. Unavailable positions keep a slot. If an unchanged number conflicts, change the start or select the full sequence.

---

[← All tools](README.md) · [Match Viewport Type →](copy-port-type.md)
