[All tools](README.md) · [Systems](README.md#systems) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PortMismatch.png) Port Mismatches

Compare profiles at the two sides of a physical joint.

**GSI → Systems → Ports → Port Mismatches**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select one or both owners of the joints you want to check.

## Steps

1. Run Port Mismatches.
2. Review each pair of owner IDs and port sizes.
3. Locate the assembly before deciding whether a change is needed.

## Example

| Side A | Action | Side B | Section |
| --- | --- | --- | --- |
| Ø100 mm | Port Mismatches | Ø110 mm | Systems |

## Check your result

A joint between 100 mm and 110 mm round connectors is flagged.

## What to watch for

Oval sizes are unavailable. Each joint is shown once, even if its other owner is outside the selection. Differences over 1 mm or changes of shape are listed. Rotated rectangular profiles use sorted dimensions.

---

[← All tools](README.md) · [Junction Map →](junction-map.md)
