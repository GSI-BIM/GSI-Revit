[All tools](README.md) · [Mechanical](README.md#mechanical) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/OutdoorShare.png) Outdoor Air Share

Compare the outdoor air field with the design supply rate.

**GSI → Mechanical → Ventilation → Outdoor Air Share**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Check the ventilation fields on the host MEP spaces before comparing flows.

## Steps

1. Run Outdoor Air Share.
2. Check each percentage and investigate values above 100 percent.
3. Select a row and click Show to inspect the reported item.

## Example

| Outdoor | Action | Design | Section |
| --- | --- | --- | --- |
| 100 m³/h | Outdoor Air Share | 400 m³/h | Mechanical |

## Check your result

The ratio uses the recorded outdoor airflow divided by positive design supply.

## What to watch for

Check field availability and outdoor air calculation settings. The ratio does not measure delivered fresh air.

---

[← All tools](README.md) · [Air per Area →](air-intensity.md)
