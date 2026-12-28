[All tools](README.md) · [Systems](README.md#systems) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/AddJacket.png) Add Insulation

Create external insulation on the selected bare rigid runs.

**GSI → Systems → Insulation → Add Insulation**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select only one host category, either rigid pipes or rigid ducts. Load a suitable insulation type.

## Steps

1. Choose a type and enter the specified thickness in millimetres.
2. Check the eligible host IDs in the preview.
3. Select the rows to insulate and click Apply.

## Example

| Bare runs | Action | Apply | Section |
| --- | --- | --- | --- |
| 4 | Add Insulation | 2 layers | Systems |

## Check your result

If only two of four bare runs are selected in the preview, two new layers are created.

## What to watch for

Already insulated runs, pinned hosts, group members and design options are skipped. Review model clearances afterwards. Undo once to reverse the batch.

---

[← All tools](README.md) · [Match Insulation →](match-jacket.md)
