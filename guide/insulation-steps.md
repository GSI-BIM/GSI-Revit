[All tools](README.md) · [Systems](README.md#systems) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/InsulationSteps.png) Jacket Continuity

Compare insulation across elbows, tees and other connected fittings.

**GSI → Systems → Insulation → Jacket Continuity**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Check rigid pipes and ducts directly attached to the same fitting.

## Steps

1. Run Jacket Continuity.
2. Compare adjacent run IDs, layer types and thicknesses.
3. Inspect any transition before editing the insulation.

## Example

| Left | Action | Right | Section |
| --- | --- | --- | --- |
| 25 mm | Jacket Continuity | Bare | Systems |

## Check your result

One row per affected fitting describes different jackets or bare neighbours.

## What to watch for

Intentional changes at branches are included. The fitting jacket itself is outside the comparison.

---

[← All tools](README.md) · [Bare Runs →](bare-runs.md)
