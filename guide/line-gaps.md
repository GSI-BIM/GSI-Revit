[All tools](README.md) · [Detail](README.md#detail) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/LineGaps.png) Endpoint Gaps

Locate small nonzero gaps between endpoints of straight detail lines.

**GSI → Detail → Linework → Endpoint Gaps**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the detail and decide the largest model gap worth checking.

## Steps

1. Enter a tolerance in model millimetres.
2. Read the example gap and partner ID for each line.
3. Show the line and inspect its intended connection.

## Example

| Limit | Action | Gap found | Section |
| --- | --- | --- | --- |
| 2 mm | Endpoint Gaps | 1 mm | Detail |

## Check your result

A 1 mm gap appears when the search limit is 2 mm.

## What to watch for

The tool reports one example per line. Coincident ends, curved lines and endpoint-to-middle distances are excluded. Nearby ends can belong to separate details.

---

[← All tools](README.md) · [Parallel Lines →](parallel-copies.md)
