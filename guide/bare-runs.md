[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.0-preview.1/Guide.html)

# ![](icons/BareRuns.png) Bare Runs

Locate selected rigid pipes and ducts without external insulation.

**GSI Systems → Insulation → Bare Runs**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select rigid pipe and duct runs in the area under review.

## Steps

1. Run Bare Runs.
2. Check the number of hosts without an external layer.
3. Select the runs that need further review.

## Example

| Duct | Action | Outside | Group |
| --- | --- | --- | --- |
| Lining only | Bare Runs | Bare | Networks |

## Check your result

A duct with internal lining only is listed as bare on the outside.

## What to watch for

The check ignores fittings and flexible runs. Some services can intentionally remain bare. Compare results with the project insulation schedule.

---

[← Lesson index](README.md) · [Insulation List →](insulation-list.md)
