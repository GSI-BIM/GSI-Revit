[All tools](README.md) · [Space](README.md#space) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RoomNeighbors.png) Room Neighbours

List adjacent rooms connected by a door.

**GSI → Space → Room access → Room Neighbours**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a host project with enclosed rooms. Choose a phase when prompted.

## Steps

1. Run Room Neighbours.
2. Find one room and inspect its distinct neighbours.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Room | Action | Connected | Section |
| --- | --- | --- | --- |
| Hall | Room Neighbours | Office | Space |

## Check your result

Rows list rooms on the opposite side of a shared door.

## What to watch for

Open passages without a door family are not connections in this report.

---

[← All tools](README.md) · [Room Clusters →](room-islands.md)
