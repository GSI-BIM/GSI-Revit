[All tools](README.md) · [Sheets](README.md#sheets) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.9/Guide.html)

# ![](icons/SheetRenumber.png) Renumber Sheets

Change sheet numbers as a sequence with a shared prefix and suffix.

**GSI → Sheets → Production → Renumber Sheets**

Hold **Shift** and click the command to read these steps in Revit without starting it.

[Watch the short video](video/renumber-sheets.mp4) · Recorded with an earlier English interface.

## Before you start

Save a project copy. Check which sheet numbers are already used outside the intended section.

## Steps

1. Choose one **Section** or the entire sheet list. Review the sheet names and their current order. Sheets are sorted by their current numbers.
2. Enter **M-** in **Prefix** and **101** in **Start at**. Leave **Suffix** blank for this exercise. Inspect **Before → After** and check the first and last rows.
3. Resolve every conflict, then click **Renumber**. Check skipped or locked sheets in the results. Review the browser and a sheet list before saving.

## Example

| Section | Start at | Prefix | New sheets |
| --- | --- | --- | --- |
| Mechanical | 101 | M- | M-101, M-102 |

## Check your result

The first two proposed numbers should be **M-101** and **M-102**.

## What to watch for

If a number is already taken, choose a different start or prefix. Include unaffected sheets in the conflict check before applying the sequence.

---

[← All tools](README.md) · [Title Block Text →](border-text.md)
