[All tools](README.md) · [Coordination](README.md#coordination) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PlanCoverage.png) Missing Floor Plans

Find levels that have no associated floor plan.

**GSI → Coordination → Datums → Missing Floor Plans**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. This report reads project-wide data.

## Steps

1. Run Missing Floor Plans.
2. Check the level name and elevation.
3. Review whether the level requires a plan.

## Example

| Level | Action | Floor plans | Section |
| --- | --- | --- | --- |
| Roof | Missing Floor Plans | 0 | Coordination |

## Check your result

Only levels without any non-template floor plan appear.

## What to watch for

Reflected ceiling plans and structural plans do not count. Auxiliary levels may need no view.

---

[← All tools](README.md) · [Phase Counts →](phase-loads.md)
