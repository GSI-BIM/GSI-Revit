[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.0-preview.1/Guide.html)

# ![](icons/WaterCapacity.png) Pipe Capacity

Estimate the internal volume of selected rigid pipes in litres.

**GSI Systems → Quantities → Pipe Capacity**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select pipes with known inner diameters in the host model.

## Steps

1. Run Pipe Capacity.
2. Check the bore and centreline length for each row.
3. Compare the total and the number of skipped pipes.

## Example

| Bore | Action | Per metre | Group |
| --- | --- | --- | --- |
| 100 mm | Pipe Capacity | 7.85 L | Networks |

## Check your result

A 1 m pipe with an internal diameter of 100 mm holds about 7.85 L when full.

## What to watch for

The calculation assumes a cylinder at full capacity. Fittings, equipment and pipes with missing bores are outside the total. Use the actual inner diameter rather than nominal size.

---

[← Lesson index](README.md) · [Fitting Takeoff →](fitting-takeoff.md)
