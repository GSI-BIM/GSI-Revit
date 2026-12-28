[All tools](README.md) · [Sheets](README.md#sheets) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/NameSheets.png) Sheet Name Pattern

Build sheet names from sheet numbers and drawing credits.

**GSI → Sheets → Production → Sheet Name Pattern**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Check numbering and the Drawn By and Checked By fields.

## Steps

1. Enter a pattern using {number}, {name}, {drawn} or {checked}.
2. Review the proposed name on each sheet.
3. Apply selected names.

## Example

| Pattern | Action | Result | Section |
| --- | --- | --- | --- |
| {number} - {name} | Sheet Name Pattern | A01 - Lobby | Sheets |

## Check your result

Sheet numbers stay unchanged. Missing inputs exclude a sheet.

## What to watch for

Repeated sheet names are allowed. Check prefixes before reusing a pattern containing {name}.

---

[← All tools](README.md) · [Rename Titles →](rename-titles.md)
