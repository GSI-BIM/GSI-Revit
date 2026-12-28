[All tools](README.md) · [Mechanical](README.md#mechanical) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/AirChanges.png) Supply Air Changes

Estimate hourly air changes from actual supply and the modelled space volume.

**GSI → Mechanical → Ventilation → Supply Air Changes**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Check the ventilation fields on the host MEP spaces before comparing flows.

## Steps

1. Run Supply Air Changes.
2. Check the volume, supply rate and resulting air changes per hour.
3. Click Save CSV to export the visible results.

## Example

| Volume | Action | Supply | Section |
| --- | --- | --- | --- |
| 50 m³ | Supply Air Changes | 300 m³/h | Mechanical |

## Check your result

An unavailable volume or flow is identified without division by zero.

## What to watch for

Enable volume calculations in Revit and verify space boundaries. Recirculated supply may be included.

---

[← All tools](README.md) · [Outdoor Air Share →](outdoor-share.md)
