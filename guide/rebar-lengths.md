[All tools](README.md) · [Structure](README.md#structure) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RebarLengths.png) Bar Lengths

Sum reported lengths across reinforcement sets and calculate the mean length per bar.

**GSI → Structure → Reinforcement → Bar Lengths**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select standard Rebar or clear the selection to read all host Rebar instances.

## Steps

1. Read the combined length and actual bar count.
2. Compare total and mean lengths by set.
3. Show a set or save the results as CSV.

## Example

| Set length | Action | Mean | Section |
| --- | --- | --- | --- |
| 45 m | Bar Lengths | 4.5 m | Structure |

## Check your result

A set containing 10 bars with a total of 45 m has a mean length of 4.5 m.

## What to watch for

Revit Total Length already includes bar quantity. A mean may differ from individual lengths in a varying set. No allowances are added.

---

[← All tools](README.md) · [Bar Layout →](rebar-spacing.md)
