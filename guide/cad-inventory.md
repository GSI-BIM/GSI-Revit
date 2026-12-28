[All tools](README.md) · [QA](README.md#qa) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/CadInventory.png) CAD Inventory

Compare imported and linked CAD instances and check their placement and pinning.

**GSI → QA → Model checks → CAD Inventory**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the project containing the CAD files. The search covers the host project.

## Steps

1. Run CAD Inventory.
2. Search for Import, Link, a file name or a view name.
3. Choose a row and click Show or save the list as CSV.

## Example

| CAD file | Action | Placement | Section |
| --- | --- | --- | --- |
| Survey.dwg | CAD Inventory | Link in model | QA |

## Check your result

A DWG imported only into a drafting view shows the view name and the import status.

## What to watch for

The count refers to placed instances. A CAD file placed twice produces two rows. CAD geometry nested inside another file may require inspection there.

---

[← All tools](README.md) · [Repeated Marks →](duplicate-marks.md)
