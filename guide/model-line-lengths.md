[All tools](README.md) · [Coordination](README.md#coordination) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/ModelLineLengths.png) Model Curve Totals

Sum the lengths of bounded model curves by line style.

**GSI → Coordination → Model checks → Model Curve Totals**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. This report reads project-wide data.

## Steps

1. Run Model Curve Totals.
2. Review the number of curves and total length.
3. Compare line styles or export the results.

## Example

| Curves | Action | Length | Section |
| --- | --- | --- | --- |
| 18 | Model Curve Totals | 42 m | Coordination |

## Check your result

One row per style shows curve count and bounded length in metres.

## What to watch for

Detail curves are excluded. All options are included. Unbounded curves contribute no length.

---

[← All tools](README.md) · [Persistent IDs →](unique-ids.md)
