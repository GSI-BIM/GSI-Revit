[All tools](README.md) · [Space](README.md#space) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RoomOffsets.png) Room Base Offsets

Identify rooms above or below their base level.

**GSI → Space → Room limits → Room Base Offsets**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a host project with enclosed rooms. Choose a phase when prompted.

## Steps

1. Run Room Base Offsets.
2. Check the signed lower offsets and levels.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Level | Action | Offset | Section |
| --- | --- | --- | --- |
| L1 | Room Base Offsets | 100 mm | Space |

## Check your result

Only rooms with nonzero lower offsets appear.

## What to watch for

Small numeric noise below 0.001 mm is ignored.

---

[← All tools](README.md) · [Room Upper Limits →](room-tops.md)
