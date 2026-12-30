[All tools](README.md) · [MEP](README.md#mep) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.8/Guide.html)

# ![](icons/TraceMeasure.png) Sum Parameters

Read numeric totals without writing values to elements.

**GSI → MEP → HVAC → Sum Parameters**

**GSI → MEP → Plumbing / Fire → Sum Parameters**

Hold **Shift** and click the command to read these steps in Revit without starting it.

[Watch the short video](video/sum-parameters.mp4) · Recorded with an earlier English interface.

## Before you start

Decide whether you need a selection total or a full plumbing and fire model summary.

## Steps

1. Find both **Sum Parameters** buttons on **GSI → MEP**. For a selection total, select two ducts and use the **HVAC** panel. The **Plumbing / Fire** button scans supported systems across the host, regardless of your current selection.
2. Click **Sum Parameters** on the intended panel. In HVAC, choose **Entire selection** for one combined summary or choose a group to narrow the comparison. In Plumbing / Fire, review the detected categories.
3. Compare the length totals for like units. In HVAC, change the selection to update the summary. Use **Open in Window** when you want a larger view.

## Example

| HVAC selection | Group | Length | Total |
| --- | --- | --- | --- |
| 2 ducts | Entire selection | 2 m + 3 m | 5 m |

## Check your result

With two straight ducts of 2 m and 3 m, expect 5 m in total.

## What to watch for

If a field is missing, select elements that share a numeric parameter. For a mixed-discipline selection use HVAC and Entire selection.

---

[← All tools](README.md) · [Sort Order →](sort-order.md)
