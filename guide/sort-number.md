[All tools](README.md) · [Data](README.md#data) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SortNumber.png) Number by Field

Assign successive codes in the order of an existing text field.

**GSI → Data → Number and compare → Number by Field**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select instances with a populated sort field and a separate blank text destination.

## Steps

1. Choose a sort field. Values sort alphabetically, then by ID text.
2. Choose a destination and enter the first code including any prefix and leading zeros.
3. Review the sequence and apply the rows to number.

## Example

| First code | Action | If E-008 exists | Section |
| --- | --- | --- | --- |
| E-007 | Number by Field | E-007, E-009 | Data |

## Check your result

Occupied codes in that parameter across the selected categories are reserved. Existing destination values are preserved.

## What to watch for

Use equally padded sort values to keep 2 ahead of 10. Excluding preview rows leaves gaps.

---

[← All tools](README.md) · [Number by Position →](spatial-number.md)
