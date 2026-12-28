[All tools](README.md) · [Documentation](README.md#documentation) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PortCentres.png) Viewport Centres

Measure drawing centre coordinates from each title block insertion.

**GSI → Documentation → Sheet layout → Viewport Centres**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. This report reads project-wide data.

## Steps

1. Run Viewport Centres.
2. Find the sheet number and view name.
3. Compare X and Y positions across similar sheets.

## Example

| X | Action | Y | Section |
| --- | --- | --- | --- |
| 210 mm | Viewport Centres | 148 mm | Documentation |

## Check your result

Each viewport has two offsets or a missing-origin notice.

## What to watch for

Centres exclude viewport labels. Compare only title blocks with matching origins and orientations.

---

[← All tools](README.md) · [Schedule Parts →](split-schedules.md)
