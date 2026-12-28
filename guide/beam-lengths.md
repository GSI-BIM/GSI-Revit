[All tools](README.md) · [Structure](README.md#structure) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/BeamLengths.png) Beam Lengths

Compare location curve lengths with the cut lengths reported by Revit.

**GSI → Structure → Framing → Beam Lengths**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select framing instances or clear the selection to scan all structural framing in the host project.

## Steps

1. Read the axis and cut totals in metres.
2. Compare each cut length with its axis.
3. Choose an item and use Show or save the table as CSV.

## Example

| Axis | Action | Cut | Section |
| --- | --- | --- | --- |
| 6 m | Beam Lengths | 5.9 m | Structure |

## Check your result

For a 6 m axis and a 5.9 m cut, the difference is −100 mm.

## What to watch for

Missing quantities are labelled n/a and excluded from the corresponding totals. Braces in Structural Framing are included.

---

[← All tools](README.md) · [Framing Nodes →](beam-junctions.md)
