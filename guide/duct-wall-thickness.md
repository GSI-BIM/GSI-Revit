[All tools](README.md) · [MEP](README.md#mep) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.9/Guide.html)

# ![](icons/DuctWallThickness.png) Duct Wall Thickness

Calculate GSI_DuctWallThickness for rigid ducts and fittings.

**GSI → MEP → Ductwork → Duct Wall Thickness**

Hold **Shift** and click the command to read these steps in Revit without starting it.

[Watch the short video](video/duct-wall-thickness.mp4) · Recorded with an earlier English interface.

## Before you start

Use an editable copy. Review the built-in estimating rules against your specification. The calculation uses material, dimensions and fire protection.

## Steps

1. Check the material in the duct type name. Use **Galvanized**, **Galvanised**, **Stainless** or **Black Steel** as appropriate. Russian material names for galvanised, stainless and black steel are also recognised. Inspect any system value in GSI_DuctWallOverride. A positive override takes priority.
2. Click **Duct Wall Thickness** and read the completion message. The first run may prepare the required parameters only. In that case review any overrides and run the calculation again.
3. Inspect **GSI_DuctWallThickness** and the skip report. Use **Thickness Issues in 3D** in the same project for unresolved elements. Check the displayed length units.

## Example

| Type | System override | Run | Thickness |
| --- | --- | --- | --- |
| Galvanized | 0.8 mm | Calculate | 0.8 mm |

## Check your result

An eligible duct with a 0.8 mm system override should show 0.8 mm.

## What to watch for

Use your project specification to choose an override. For skipped rows, check material wording, geometry, system and write access before recalculating.

---

[← All tools](README.md) · [Thickness Issues in 3D →](thickness-issues.md)
