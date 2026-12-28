[All tools](README.md) · [Space](README.md#space) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/AreaDuplicates.png) Repeated Area Numbers

Check for repeated area numbers within one scheme.

**GSI → Space → Area plans → Repeated Area Numbers**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a host project with area plans. The review is limited to one scheme at a time.

## Steps

1. Run Repeated Area Numbers.
2. Select the area scheme to audit.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Number | Action | Copies | Section |
| --- | --- | --- | --- |
| A-22 | Repeated Area Numbers | 2 | Space |

## Check your result

Each repeated nonblank number lists the affected IDs.

## What to watch for

The check includes unplaced entries and ignores case and outer spaces.

---

[← All tools](README.md) · [Area Boundary Lengths →](area-boundary-runs.md)
