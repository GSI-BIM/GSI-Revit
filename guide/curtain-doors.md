[All tools](README.md) · [Envelope](README.md#envelope) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/CurtainDoors.png) Curtain Wall Doors

Locate door instances replacing curtain panels.

**GSI → Envelope → Curtain walls → Curtain Wall Doors**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. The report checks all relevant instances across phases, regardless of selection.

## Steps

1. Run Curtain Wall Doors.
2. Compare door marks and host IDs.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Door | Action | Wall | Section |
| --- | --- | --- | --- |
| D17 | Curtain Wall Doors | 710 | Envelope |

## Check your result

Each identified curtain door points to its parent wall.

## What to watch for

Only door-category elements returned by the curtain grid are included.

---

[← All tools](README.md) · [Roof Areas →](roof-takeoff.md)
