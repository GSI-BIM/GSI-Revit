[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.0-preview.1/Guide.html)

# ![](icons/DuctNaming.png) GSI MEP for HVAC

Check selected lengths, prepare duct descriptions and number mechanical equipment.

**GSI Model → Start → User Guide**

Choose **GSI Model → Start → User Guide** to read this topic in Revit.

## Before you start

Open a working copy containing two ducts of known length. Some neighbouring tools update the entire model.

## Steps

1. Open **GSI MEP** and find the **HVAC** panel. Use **Ductwork** for duct thickness, descriptions and unions. Use **Equipment** for schedule fields and device numbering.
2. Select two duct segments in the model. Choose segments of the same category so both expose a length value.
3. Click **Sum Parameters** in **HVAC** and choose **Entire selection**. Look for the length total. The separate button under **Plumbing / Fire** scans supported systems throughout the host project.

## Example

| Tab | Panel | Select | Total |
| --- | --- | --- | --- |
| GSI MEP | HVAC | 2 ducts | 5 m |

## Check your result

A 2 m duct and a 3 m duct should contribute **5 m** together.

## What to watch for

For a mechanical schedule, check system names and sort order first. Review the **Quantity** menu in **HVAC**, fill descriptions and use **GSI Data → Schedules → Create Schedule**.

---

[← Lesson index](README.md) · [Sum Parameters →](sum-parameters.md)
