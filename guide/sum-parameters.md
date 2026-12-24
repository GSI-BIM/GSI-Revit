[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.2.0-preview.2/Guide.html)

# ![](icons/LineLength.png) Sum Parameters

Read numeric totals without writing values to elements.

**GSI → Mode → HVAC   /   Parameters → Sum Parameters**

**GSI → Mode → Plumbing / Fire   /   Parameters → Sum Parameters**

[Download the 0:23 video example](https://github.com/GSI-BIM/GSI-Revit/raw/v0.2.0-preview.2/guide/video/sum-parameters.mp4) · English on-screen instructions, no audio.

## Before you start

Decide whether you need a selection total or a full plumbing and fire model summary.

## Steps

1. For a selection total, choose **HVAC** and select two ducts. For model totals, switch to **Plumbing / Fire**. That mode scans supported systems across the host, regardless of your current selection.
2. Click **Sum Parameters** and review the groups. In HVAC, choose **Entire selection** for one combined summary or choose a group to narrow the comparison. In Plumbing / Fire, review the detected categories.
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

[← Lesson index](README.md) · [Sort Order →](sort-order.md)
