[All tools](README.md) · [Power](README.md#power) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/LightCoverage.png) Light Coverage

Audit room lighting counts including rooms without a fitting or a particular fixture type.

**GSI → Power → Lighting and devices → Light Coverage**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use enclosed architectural rooms in the last host phase.

## Steps

1. Run Light Coverage.
2. Enter optional room and lighting type name fragments, or leave them blank for all placements.
3. Inspect zero counts and compare the family mix.

## Example

| Room | Action | Matches | Section |
| --- | --- | --- | --- |
| Office | Light Coverage | 0 | Power |

## Check your result

Each matching room shows the matching count, total lighting count and type breakdown.

## What to watch for

Only host room associations are included. An inventory count does not measure illumination.

---

[← All tools](README.md) · [Lights by Room →](lighting-by-room.md)
