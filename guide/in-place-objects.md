[All tools](README.md) · [Health](README.md#health) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/InPlaceObjects.png) In-Place Families

Locate in-place family instances before reviewing model complexity.

**GSI → Health → Geometry → In-Place Families**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. The report scans all placements of in-place families.

## Steps

1. Run In-Place Families.
2. Filter the rows by category, family name or level.
3. Choose one row and click Show in a suitable model view.

## Example

| Family | Action | Copies | Section |
| --- | --- | --- | --- |
| Lobby bench | In-Place Families | 12 | Health |

## Check your result

Each placement lists its family ID, repetition count and level.

## What to watch for

Copies of a single family share an ID. Review frequent copies as candidates for a loadable family.

---

[← All tools](README.md) · [Distant Geometry →](far-geometry.md)
