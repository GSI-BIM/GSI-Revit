[All tools](README.md) · [MEP](README.md#mep) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.8/Guide.html)

# ![](icons/ThicknessIssues.png) Thickness Issues in 3D

Locate elements skipped during the latest duct wall thickness calculation.

**GSI → MEP → Ductwork → Thickness Issues in 3D**

Hold **Shift** and click the command to read these steps in Revit without starting it.

[Watch the short video](video/thickness-issues.mp4) · Recorded with an earlier English interface.

## Before you start

Complete a calculation first and keep the same project open. The tool needs reported issues and permission to create a view.

## Steps

1. Note a skipped ID in the **Duct Wall Thickness** report.
2. Click **Thickness Issues in 3D** in the same document. Wait for the review view to open. Match the displayed components with the reported IDs.
3. Inspect the duct type, dimensions and system. Resolve the cause, then run **Duct Wall Thickness** again to refresh the results.

## Example

| Report | Locate | Fix | Rerun |
| --- | --- | --- | --- |
| 1 skipped duct | 3D review | Type material | Check skips |

## Check your result

The corrected ID should leave the new skip report.

## What to watch for

If no view opens, confirm the last run calculated values and reported skipped elements. Repeat the calculation if you changed documents or the model has changed.

---

[← All tools](README.md) · [Duct Wall Thickness →](duct-wall-thickness.md)
