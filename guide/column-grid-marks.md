[All tools](README.md) · [Structure](README.md#structure) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/ColumnGridMarks.png) Mark by Grid

Fill blank structural column marks from the Revit Column Location Mark field.

**GSI → Structure → Columns → Mark by Grid**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select structural columns or clear the selection to review all eligible columns in the project.

## Steps

1. Review the proposed location-based marks.
2. Check suffixes on repeated grid references.
3. Select eligible rows and apply the changes.

## Example

| Location | Action | Duplicate | Section |
| --- | --- | --- | --- |
| A-3 | Mark by Grid | A-3-01 | Structure |

## Check your result

The first free grid label is used as is. Additional columns receive a numeric suffix.

## What to watch for

Revit determines the location mark. Empty location marks, existing instance marks, grouped and pinned items are skipped. Check offsets in the location text.

---

[← All tools](README.md) · [Foundation Volume →](footing-volume.md)
