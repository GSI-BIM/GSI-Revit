[All tools](README.md) · [Building](README.md#building) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RoomEdges.png) Room Boundaries

Trace the elements enclosing selected rooms at the finish face.

**GSI → Building → Rooms → Room Boundaries**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select one or more placed rooms with a calculated area.

## Steps

1. Run the tool to collect the boundary loops.
2. Find a room number in the results.
3. Select a boundary row and choose Show.

## Example

| Room | Action | Boundary | Section |
| --- | --- | --- | --- |
| 101 | Room Boundaries | Wall 245 | Building |

## Check your result

The report identifies the bounding element and its total edge length.

## What to watch for

An edge shared by two selected rooms contributes once per room. Linked edges are grouped under their link instance.

---

[← All tools](README.md) · [Skirting Length →](skirting-length.md)
