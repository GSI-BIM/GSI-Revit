[All tools](README.md) · [Envelope](README.md#envelope) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/DoorRatings.png) Door and Wall Ratings

Compare stored door rating labels with their wall hosts.

**GSI → Envelope → Doors and windows → Door and Wall Ratings**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. The report checks all relevant instances across phases, regardless of selection.

## Steps

1. Run Door and Wall Ratings.
2. Review missing values and different text side by side.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Door | Action | Wall | Section |
| --- | --- | --- | --- |
| 30 min | Door and Wall Ratings | 60 min | Envelope |

## Check your result

Each wall-hosted door shows both rating strings.

## What to watch for

Different labels can be intentional. This report makes no compliance determination.

---

[← All tools](README.md) · [Window Head Levels →](window-heads.md)
