[All tools](README.md) · [QA](README.md#qa) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/QuickReview.png) Quick Review

Run seven checks for Revit warnings, rooms and spaces, repeated marks, imported CAD, dimension overrides, title blocks and duct or pipe systems.

**GSI → QA → Coordination → Quick Review**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. The review ignores your selection and the contents of linked models.

## Steps

1. Run Quick Review. Read the affected count next to each check. Incomplete means some items could not be read.
2. Choose All findings or a check with results and click Open list. Search by ID, category or text.
3. Select a row and click Show to locate it. Use Save CSV in either table to export the visible rows.

## Example

| Pipe A12 | Action | All findings | Section |
| --- | --- | --- | --- |
| 2 findings | Quick Review | 1 pipe | QA |

## Check your result

A pipe with a repeated mark and no system appears once in All findings, with both reasons. The model stays unchanged.

## What to watch for

Some findings are intentional. Check phases and design options before changing marks. Look for unplaced rooms in a schedule.

---

[← All tools](README.md) · [Approved Values →](allowed-values.md)
