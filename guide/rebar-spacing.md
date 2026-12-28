[All tools](README.md) · [Structure](README.md#structure) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RebarSpacing.png) Bar Layout

Inspect layout rules, bar spacing and excluded positions in reinforcement sets.

**GSI → Structure → Reinforcement → Bar Layout**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select standard Rebar or clear the selection to scan the host project.

## Steps

1. Read the layout rule and position count.
2. Compare excluded positions and the reported spacing in millimetres.
3. Show the chosen sets to inspect their layout.

## Example

| Positions | Action | Excluded | Section |
| --- | --- | --- | --- |
| 10 | Bar Layout | 1 | Structure |

## Check your result

Ten positions containing nine bars show one excluded position.

## What to watch for

Single bars and sets with no reported spacing show n/a. The spacing parameter need not describe every physical gap.

---

[← All tools](README.md) · [Set Partition →](rebar-partition.md)
