[All tools](README.md) · [Documentation](README.md#documentation) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PortTypeUsage.png) Viewport Styles

Count placed viewports and sheets by viewport type.

**GSI → Documentation → Sheet layout → Viewport Styles**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. This report reads project-wide data.

## Steps

1. Run Viewport Styles.
2. Compare viewport totals for each type.
3. Check how many sheets would be affected by a type change.

## Example

| Placements | Action | Sheets | Section |
| --- | --- | --- | --- |
| 12 | Viewport Styles | 7 | Documentation |

## Check your result

Views sharing one sheet count as separate placements and a single sheet.

## What to watch for

Only placed viewports on real sheets are included. Schedules use separate placement objects.

---

[← All tools](README.md) · [Viewport Centres →](port-centres.md)
