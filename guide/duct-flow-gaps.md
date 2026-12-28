[All tools](README.md) · [Mechanical](README.md#mechanical) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/DuctFlowGaps.png) Idle Ducts

Find rigid duct runs without a usable airflow calculation.

**GSI → Mechanical → Duct analysis → Idle Ducts**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use rigid host ducts. Placeholders and flexible ducts are excluded.

## Steps

1. Run Idle Ducts.
2. Check each system name and distinguish zero from missing flow.
3. Click Save CSV to export the visible results.

## Example

| Duct | Action | Flow | Section |
| --- | --- | --- | --- |
| SA-1 | Idle Ducts | Missing | Mechanical |

## Check your result

Only ducts with a missing or effectively zero flow rate appear.

## What to watch for

Check calculation settings and open ends. This report does not determine why a flow is missing.

---

[← All tools](README.md) · [Duct Undersides →](duct-clear-height.md)
