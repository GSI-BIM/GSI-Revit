[All tools](README.md) · [Mechanical](README.md#mechanical) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SpaceLoads.png) Thermal Demand

Compare calculated heating and cooling loads with their design counterparts.

**GSI → Mechanical → Space loads → Thermal Demand**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use a host model with MEP spaces. Check the intended phase and space boundaries.

## Steps

1. Run Thermal Demand.
2. Review each heating and cooling pair in watts.
3. Click Save CSV to export the visible results.

## Example

| Design | Action | Calculated | Section |
| --- | --- | --- | --- |
| 950 W | Thermal Demand | 890 W | Mechanical |

## Check your result

Design and calculated values appear together with the difference for each pair.

## What to watch for

An unset analysis result is unavailable. Run the project analysis separately if necessary.

---

[← All tools](README.md) · [Lighting Demand →](space-lighting.md)
