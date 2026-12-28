[All tools](README.md) · [Space](README.md#space) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/DoorCounts.png) Doors per Room

Count door associations and find rooms with no associated doors.

**GSI → Space → Room access → Doors per Room**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a host project with enclosed rooms. Choose a phase when prompted.

## Steps

1. Run Doors per Room.
2. Search the count or inspect the associated IDs.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Room | Action | Doors | Section |
| --- | --- | --- | --- |
| 202 | Doors per Room | 3 | Space |

## Check your result

Each enclosed room reports a count of distinct doors.

## What to watch for

Door family calculation points and phase settings affect association.

---

[← All tools](README.md) · [Room Neighbours →](room-neighbors.md)
