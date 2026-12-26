[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.0-preview.1/Guide.html)

# ![](icons/ParallelCopies.png) Parallel Lines

Create offset copies of selected straight detail lines in the same view.

**GSI Detail → Linework → Parallel Lines**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select unpinned straight detail lines outside groups in this view.

## Steps

1. Enter the perpendicular distance in model millimetres.
2. Choose Up or right, or Down or left.
3. Review the signed offsets and apply selected rows.

## Example

| Offset | Action | Copies | Group |
| --- | --- | --- | --- |
| 100 mm | Parallel Lines | 1 per line | Drawing |

## Check your result

Each approved line gets one parallel copy of the same length and line style.

## What to watch for

For angled lines the larger movement determines the side. Negative numbers mean left or down. Corners remain untrimmed. Individual overrides are not copied.

---

[← Lesson index](README.md) · [Colour Outlines →](mark-elements.md)
