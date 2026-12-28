[All tools](README.md) · [Power](README.md#power) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PanelTrace.png) Circuit Rooms

Map power circuits to rooms using their actual connected load elements.

**GSI → Power → Circuits → Circuit Rooms**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use host project electrical circuits and architectural rooms.

## Steps

1. Run Circuit Rooms.
2. Filter by board, circuit or room number and review loads without assignments.
3. Select a circuit for inspection or export the register.

## Example

| Panel | Action | Rooms | Section |
| --- | --- | --- | --- |
| DB1 | Circuit Rooms | 102, 105 | Power |

## Check your result

Each circuit lists its source board, rooms, load counts and unassigned count.

## What to watch for

Room data uses the last host phase. Circuits across links and spare positions are excluded.

---

[← All tools](README.md) · [Circuit Extents →](panel-exceptions.md)
