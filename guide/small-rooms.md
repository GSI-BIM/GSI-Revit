[All tools](README.md) · [Space](README.md#space) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SmallRooms.png) Small Rooms

Find enclosed rooms smaller than a specified area.

**GSI → Space → Room limits → Small Rooms**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a host project with enclosed rooms. Choose a phase when prompted.

## Steps

1. Run Small Rooms.
2. Enter the positive area limit in square metres.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Limit | Action | Room | Section |
| --- | --- | --- | --- |
| 3 m² | Small Rooms | 1.2 m² | Space |

## Check your result

Enclosed rooms below the limit are sorted by area.

## What to watch for

Zero-area and unplaced rooms are covered by Room and Space Issues.

---

[← All tools](README.md) · [Doors per Room →](door-counts.md)
