[All tools](README.md) · [Structure](README.md#structure) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/BeamMarks.png) Number Beams

Assign consecutive instance marks to structural framing with blank marks.

**GSI → Structure → Framing → Number Beams**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select framing or clear the selection to consider the whole project. Braces are included.

## Steps

1. Enter a prefix such as B-.
2. Review marks in elevation, Y and X order.
3. Select only the rows to update and apply.

## Example

| Reserved | Action | Next | Section |
| --- | --- | --- | --- |
| B-001 | Number Beams | B-002 | Structure |

## Check your result

The selected framing receives new marks. Existing marks in the category are reserved.

## What to watch for

Position uses the curve midpoint or insertion point. Unlocated items sort first. Numbers are reserved before row selection, so gaps are possible. Pinned and grouped elements are skipped.

---

[← All tools](README.md) · [Column Levels →](column-spans.md)
