[All tools](README.md) · [Piping](README.md#piping) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RoomDeviceMarks.png) Device Marks

Fill blank fixture marks using host room numbers and separate category sequences.

**GSI → Piping → Plumbing fixtures → Device Marks**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select plumbing fixtures or lighting fixtures assigned to rooms in the last host phase.

## Steps

1. Run Device Marks.
2. Review the PF and LT prefixes, room identifiers and sequence numbers.
3. Choose the rows to apply and confirm.

## Example

| Room | Action | Mark | Section |
| --- | --- | --- | --- |
| 305 | Device Marks | LT-305-01 | Piping |

## Check your result

Only the selected editable blank marks receive new values. Existing marks remain unchanged.

## What to watch for

Both categories reserve their existing marks. Unassigned, grouped and pinned instances are excluded.

---

[← All tools](README.md) · [Fixture Assignments →](fixture-rooms.md)
