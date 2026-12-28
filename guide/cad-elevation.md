[All tools](README.md) · [Coordination](README.md#coordination) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/CadElevation.png) CAD Origin Z

Measure the transform origin elevation of each CAD instance.

**GSI → Coordination → CAD files → CAD Origin Z**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use a host project containing the relevant CAD placements.

## Steps

1. Run CAD Origin Z.
2. Find the placement by name and owner.
3. Compare Z in metres with the expected origin.

## Example

| Origin | Action | Height | Section |
| --- | --- | --- | --- |
| Z | CAD Origin Z | 3 m | Coordination |

## Check your result

Each row shows the transform origin relative to host internal zero.

## What to watch for

An origin at zero can still contain remote geometry.

---

[← All tools](README.md) · [Pin CAD →](lock-cad.md)
