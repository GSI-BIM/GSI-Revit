[All tools](README.md) · [Sheets](README.md#sheets) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RenameTitles.png) Rename Titles

Replace text in sheet, view and schedule names or name sheets from their placed drawings.

**GSI → Sheets → Production → Rename Titles**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a project. Placeholders, templates, internal schedules and linked models are skipped.

## Steps

1. Choose Find and replace or Name sheets from views.
2. Enter search text, replacement and scope, or choose a separator for multiple views.
3. Click Preview changes. Review current and proposed names and apply only the selected rows.

## Example

| Views | Action | Sheet name | Section |
| --- | --- | --- | --- |
| Plan, Section | Rename Titles | Plan - Section | Sheets |

## Check your result

One batch renames the selected items. Sheet numbers and custom Title on Sheet values stay unchanged.

## What to watch for

A blank replacement removes text. Automatic naming joins drawings in detail number order, ignoring legends, schedules, title blocks and sheets without drawings.

---

[← All tools](README.md) · [Create Sheets →](new-sheets.md)
