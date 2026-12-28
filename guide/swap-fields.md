[All tools](README.md) · [Data](README.md#data) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SwapFields.png) Swap Fields

Correct an import that put two sets of text in each other's fields.

**GSI → Data → Text → Swap Fields**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select the affected instances. Both fields must be writable and populated.

## Steps

1. Choose the first field.
2. Choose the second field and check both values on each preview row.
3. Apply the rows that need exchanging.

## Example

| Before | Action | After | Section |
| --- | --- | --- | --- |
| Zone = Blue, Finish = 03 | Swap Fields | Zone = 03, Finish = Blue | Data |

## Check your result

Each approved instance exchanges both values in one transaction. Equal or blank pairs are skipped.

## What to watch for

Use a small selection to confirm the direction of the imported data.

---

[← All tools](README.md) · [Copy Field →](copy-field.md)
