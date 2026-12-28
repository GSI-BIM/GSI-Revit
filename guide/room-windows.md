[All tools](README.md) · [Space](README.md#space) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RoomWindows.png) Windows per Room

Locate rooms with no associated window and count window instances.

**GSI → Space → Room access → Windows per Room**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a host project with enclosed rooms. Choose a phase when prompted.

## Steps

1. Run Windows per Room.
2. Review the window count and associated IDs.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Room | Action | Windows | Section |
| --- | --- | --- | --- |
| 103 | Windows per Room | 2 | Space |

## Check your result

Each enclosed room has one row including zero-window rooms.

## What to watch for

Both sides of an interior window may be associated.

---

[← All tools](README.md) · [Window to Floor Ratio →](room-daylight.md)
