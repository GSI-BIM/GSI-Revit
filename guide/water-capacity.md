[All tools](README.md) · [Systems](README.md#systems) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/WaterCapacity.png) Pipe Capacity

Estimate the internal volume of selected rigid pipes in litres.

**GSI → Systems → Quantities → Pipe Capacity**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select pipes with known inner diameters in the host model.

## Steps

1. Run Pipe Capacity.
2. Check the bore and centreline length for each row.
3. Compare the total and the number of skipped pipes.

## Example

| Bore | Action | Per metre | Section |
| --- | --- | --- | --- |
| 100 mm | Pipe Capacity | 7.85 L | Systems |

## Check your result

A 1 m pipe with an internal diameter of 100 mm holds about 7.85 L when full.

## What to watch for

The calculation assumes a cylinder at full capacity. Fittings, equipment and pipes with missing bores are outside the total. Use the actual inner diameter rather than nominal size.

---

[← All tools](README.md) · [Fitting Takeoff →](fitting-takeoff.md)
