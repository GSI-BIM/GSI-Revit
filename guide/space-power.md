[All tools](README.md) · [Mechanical](README.md#mechanical) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SpacePower.png) Equipment Demand

Audit actual power loads against the design power budget in each MEP space.

**GSI → Mechanical → Space loads → Equipment Demand**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use a host model with MEP spaces. Check the intended phase and space boundaries.

## Steps

1. Run Equipment Demand.
2. Review positive and negative differences in watts.
3. Click Save CSV to export the visible results.

## Example

| Design | Action | Actual | Section |
| --- | --- | --- | --- |
| 600 W | Equipment Demand | 640 W | Mechanical |

## Check your result

Positive values mean recorded power exceeds the design value.

## What to watch for

These are space power fields. Check the circuit schedule separately for panel loading.

---

[← All tools](README.md) · [Zone Totals →](space-zones.md)
