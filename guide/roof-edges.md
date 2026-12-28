[All tools](README.md) · [Envelope](README.md#envelope) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RoofEdges.png) Roof Perimeters

Estimate roof edge runs from reported perimeter parameters.

**GSI → Envelope → Roofs → Roof Perimeters**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. The report checks all relevant instances across phases, regardless of selection.

## Steps

1. Run Roof Perimeters.
2. Look for unavailable perimeter values before taking the total.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Roofs | Action | Run | Section |
| --- | --- | --- | --- |
| 2 | Roof Perimeters | 74 m | Envelope |

## Check your result

Each roof reports its available model perimeter.

## What to watch for

Openings and interior edges can contribute. Measure eaves separately.

---

[← All tools](README.md) · [Roof Windows →](roof-glazing.md)
