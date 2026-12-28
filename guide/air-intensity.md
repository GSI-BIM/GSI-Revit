[All tools](README.md) · [Mechanical](README.md#mechanical) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/AirIntensity.png) Air per Area

Normalise actual supply flow by the floor area of each MEP space.

**GSI → Mechanical → Ventilation → Air per Area**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Check the ventilation fields on the host MEP spaces before comparing flows.

## Steps

1. Run Air per Area.
2. Compare the supply rate per square metre across similar spaces.
3. Click Save CSV to export the visible results.

## Example

| Area | Action | Flow | Section |
| --- | --- | --- | --- |
| 60 m² | Air per Area | 180 m³/h | Mechanical |

## Check your result

The result is shown in cubic metres per hour per square metre.

## What to watch for

The calculation uses the Revit space area. Confirm boundary settings before comparing floors.

---

[← All tools](README.md) · [Terminal Assignments →](terminal-map.md)
