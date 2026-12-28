[All tools](README.md) · [Space](README.md#space) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RoomTops.png) Room Upper Limits

Inspect room upper levels and limit offsets.

**GSI → Space → Room limits → Room Upper Limits**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a host project with enclosed rooms. Choose a phase when prompted.

## Steps

1. Run Room Upper Limits.
2. Compare the top level and upper offset for each room.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Upper | Action | Offset | Section |
| --- | --- | --- | --- |
| L3 | Room Upper Limits | -150 mm | Space |

## Check your result

Each row shows the assigned upper limit and its offset.

## What to watch for

Actual room geometry may be capped by bounding elements below the limit.

---

[← All tools](README.md) · [Room Volumes →](room-volumes.md)
