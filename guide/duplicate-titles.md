[All tools](README.md) · [Issue](README.md#issue) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/DuplicateTitles.png) Repeated Titles

Find sheets that share a title despite differences in case or spacing.

**GSI → Issue → Sheet data → Repeated Titles**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use this report to check the drawing index.

## Steps

1. Run Repeated Titles.
2. Compare the sheet numbers beside each repeated title.
3. Open a sheet or export the visible rows.

## Example

| Sheet title | Action | Matches | Section |
| --- | --- | --- | --- |
| Roof Plan | Repeated Titles | A201, A301 | Issue |

## Check your result

Sheets called East Wing and EAST WING appear in the same group.

## What to watch for

Identical titles can be valid. Sheet numbers are not compared as part of the title.

---

[← All tools](README.md) · [Sheet List →](sheet-list-flag.md)
