[All tools](README.md) · [MEP](README.md#mep) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RoomAssetMarks.png) Asset Marks

Fill blank marks on selected mechanical units using their MEP space numbers.

**GSI → MEP → Equipment → Asset Marks**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select equipment assigned to numbered host spaces in the last phase.

## Steps

1. Run Asset Marks.
2. Review each proposed EQ mark and its source space.
3. Select the equipment rows to update and confirm.

## Example

| Space | Action | Mark | Section |
| --- | --- | --- | --- |
| 215 | Asset Marks | EQ-215-01 | MEP |

## Check your result

The selected empty marks gain the space number and a unique sequence.

## What to watch for

Existing marks are reserved across host equipment. Partial selection can leave gaps. Pinned, grouped and unassigned items are excluded.

---

[← All tools](README.md) · [Purchase Check →](procurement-gaps.md)
