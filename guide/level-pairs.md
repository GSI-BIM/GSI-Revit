[All tools](README.md) · [Coordination](README.md#coordination) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/LevelPairs.png) Near Levels

Find pairs of levels within 5 mm of one another.

**GSI → Coordination → Datums → Near Levels**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. This report reads project-wide data.

## Steps

1. Run Near Levels.
2. Find the level and its nearby neighbours.
3. Compare project elevations and examine the intended story structure.

## Example

| Gap | Action | Limit | Section |
| --- | --- | --- | --- |
| 3 mm | Near Levels | 5 mm | Coordination |

## Check your result

Each matching pair appears once at the lower or first level.

## What to watch for

Levels serving separate disciplines can deliberately share an elevation.

---

[← All tools](README.md) · [Building Storeys →](storey-flags.md)
