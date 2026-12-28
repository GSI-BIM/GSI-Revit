[All tools](README.md) · [Issue](README.md#issue) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PortOverlaps.png) Viewport Overlap

Find pairs of viewport boxes that overlap on a sheet.

**GSI → Issue → Viewports → Viewport Overlap**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use the host project with drawing views already placed.

## Steps

1. Run Viewport Overlap.
2. Check the pairs of detail numbers listed for each sheet.
3. Choose a sheet and click Show to inspect it.

## Example

| Sheet | Action | Details | Section |
| --- | --- | --- | --- |
| A201 | Viewport Overlap | 2 and 5 | Issue |

## Check your result

A pair appears when the boxes overlap by more than 0.5 mm in both directions.

## What to watch for

Labels and schedules are excluded. An intentional overlay can be valid. Each row shows up to 40 pairs and counts any remaining pairs.

---

[← All tools](README.md) · [Rotated Views →](rotated-ports.md)
