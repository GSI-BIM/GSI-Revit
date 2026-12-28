[All tools](README.md) · [Building](README.md#building) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/DoorByRoom.png) Door Marks by Room

Give unmarked doors a mark based on the adjacent room number.

**GSI → Building → Openings → Door Marks by Room**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select doors or clear the selection to consider all doors. Existing marks stay in place.

## Steps

1. Choose a phase and the From Room or To Room side.
2. Enter a prefix for the room number and sequence.
3. Review proposed marks and apply selected rows.

## Example

| To Room | Action | Door mark | Section |
| --- | --- | --- | --- |
| 201 | Door Marks by Room | D-201-01 | Building |

## Check your result

Each approved door gets a new mark with a sequence suffix.

## What to watch for

A door without its chosen room is skipped. Existing door marks are reserved across the host project. Skipped rows leave gaps.

---

[← All tools](README.md) · [Check Sill Heights →](window-sills.md)
