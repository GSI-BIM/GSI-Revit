[All tools](README.md) · [Views](README.md#views) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/NameByLevel.png) Plan Name Pattern

Rename floor plans from the names of their associated levels.

**GSI → Views → Create → Plan Name Pattern**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Check the level names in your project.

## Steps

1. Enter a pattern containing {level}.
2. Add {name} to keep the current plan name if needed.
3. Review the new names and apply selected rows.

## Example

| Pattern | Action | Name | Section |
| --- | --- | --- | --- |
| {level} - Plan | Plan Name Pattern | West 02 - Plan | Views |

## Check your result

Primary and independent plans receive level-based names.

## What to watch for

Names already in use and ambiguous results are skipped. Dependent names stay unchanged.

---

[← All tools](README.md) · [Duplicate Views →](duplicate-views.md)
