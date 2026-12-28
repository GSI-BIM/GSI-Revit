[All tools](README.md) · [Manage](README.md#manage) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RoomToItem.png) Room to Item

Populate component schedules with the room data for a specific phase.

**GSI → Manage → Parameters → Room to Item**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select family instances associated with enclosed rooms in the local model.

## Steps

1. Choose the phase if prompted and select a room text field.
2. Choose the receiving instance field.
3. Review room IDs and values, then apply the selected changes.

## Example

| Room number | Action | Equipment location | Section |
| --- | --- | --- | --- |
| 2.15 | Room to Item | 2.15 | Manage |

## Check your result

Existing and new components with a valid room receive its data. Missing room values never clear a target.

## What to watch for

The command uses the component's Room association. Doors may only have From Room and To Room.

---

[← All tools](README.md) · [Match by Key →](match-by-key.md)
