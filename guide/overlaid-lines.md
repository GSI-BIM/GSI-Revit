[All tools](README.md) · [Detail](README.md#detail) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/OverlaidLines.png) Coincident Lines

Find straight detail lines with both endpoints in nearly the same positions.

**GSI → Detail → Linework → Coincident Lines**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the view containing the detail lines to check.

## Steps

1. Run Coincident Lines.
2. Compare each result with its example partner ID.
3. Show a line and inspect the overlapping drawing.

## Example

| End offsets | Action | Result | Section |
| --- | --- | --- | --- |
| 0.05 mm | Coincident Lines | Review pair | Detail |

## Check your result

Lines with matching ends within 0.1 model mm are listed even when drawn in opposite directions.

## What to watch for

Different line styles can coincide intentionally. Partial overlaps and curved lines are excluded. The command removes nothing.

---

[← All tools](README.md) · [Endpoint Gaps →](line-gaps.md)
