[All tools](README.md) · [Envelope](README.md#envelope) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/FloorOffsets.png) Slab Offsets

Check assigned vertical offsets of floor instances.

**GSI → Envelope → Floors and ceilings → Slab Offsets**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. The report checks all relevant instances across phases, regardless of selection.

## Steps

1. Run Slab Offsets.
2. Compare offsets among floors on the same level.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Level | Action | Offset | Section |
| --- | --- | --- | --- |
| L1 | Slab Offsets | -50 mm | Envelope |

## Check your result

Each floor lists its level and signed offset.

## What to watch for

A level offset does not account for local slopes.

---

[← All tools](README.md) · [Slab Perimeters →](slab-perimeters.md)
