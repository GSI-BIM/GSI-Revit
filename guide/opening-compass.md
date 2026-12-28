[All tools](README.md) · [Building](README.md#building) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/OpeningCompass.png) Opening Orientation

Check which way door and window families face in plan.

**GSI → Building → Openings → Opening Orientation**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select instances or clear the selection to check the host project.

## Steps

1. Run the report and find a family.
2. Read its compass sector and clockwise angle.
3. Locate any unexpected result and inspect the family orientation.

## Example

| Angle | Action | Direction | Section |
| --- | --- | --- | --- |
| 90° | Opening Orientation | E | Building |

## Check your result

Each row shows a direction relative to Project North.

## What to watch for

Facing orientation can be flipped and may point into the building. Check the model before drawing conclusions about solar exposure.

---

[← All tools](README.md) · [Wall Layers →](wall-build-up.md)
