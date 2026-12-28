[All tools](README.md) · [Envelope](README.md#envelope) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SwingAudit.png) Door Handing

Audit mirrored doors and family hand and facing flip states.

**GSI → Envelope → Doors and windows → Door Handing**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. The report checks all relevant instances across phases, regardless of selection.

## Steps

1. Run Door Handing.
2. Compare mirror and flip flags before grouping door hardware.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Hand | Action | Mirror | Section |
| --- | --- | --- | --- |
| Flipped | Door Handing | No | Envelope |

## Check your result

Each door displays its three instance orientation flags.

## What to watch for

Family authoring determines how these flags affect swing.

---

[← All tools](README.md) · [Door and Wall Ratings →](door-ratings.md)
