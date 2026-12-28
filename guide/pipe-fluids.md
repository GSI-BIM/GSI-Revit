[All tools](README.md) · [Piping](README.md#piping) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PipeFluids.png) Fluid Consistency

Detect systems with multiple displayed fluid or temperature combinations.

**GSI → Piping → Hydraulics → Fluid Consistency**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Check the calculation settings for the host piping systems.

## Steps

1. Run Fluid Consistency.
2. Review each system with mixed values and the associated run counts.
3. Select a row and click Show to inspect the reported item.

## Example

| System | Action | States | Section |
| --- | --- | --- | --- |
| Heating | Fluid Consistency | 2 | Piping |

## Check your result

The summary lists distinct displayed combinations per system and highlights missing data.

## What to watch for

Temperature text follows project units and precision. Mixed readings can be intentional on complex systems.

---

[← All tools](README.md) · [Fixture Coverage →](fixture-coverage.md)
