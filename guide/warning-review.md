[All tools](README.md) · [QA](README.md#qa) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/WarningReview.png) Review Warnings

Group existing Revit warnings and locate affected or related elements.

**GSI → QA → Model checks → Review Warnings**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. This report reads the warnings already recorded by Revit.

## Steps

1. Choose a warning type or All warnings.
2. Inspect the listed IDs and the related elements.
3. Select a row and click Show, or save the results as CSV.

## Example

| Warnings | Action | Wall rows | Section |
| --- | --- | --- | --- |
| 3 on one wall | Review Warnings | 1 | QA |

## Check your result

Each current element appears once, even when several warnings refer to it.

## What to watch for

Some warnings lack a current element. Read their full text under Manage, Review Warnings. Opening this report leaves the warnings in place.

---

[← All tools](README.md) · [CAD Inventory →](cad-inventory.md)
