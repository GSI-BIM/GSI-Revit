[All tools](README.md) · [Getting started](README.md#getting-started) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.9/Guide.html)

# ![](icons/RibbonModeHvac.png) HVAC in the MEP section

Check selected lengths, prepare duct descriptions and number mechanical equipment.

Choose **GSI → Start → User Guide** to read this topic in Revit.

[Watch the short video](video/hvac.mp4) · Recorded with an earlier English interface.

## Before you start

Open a working copy containing two ducts of known length. Some neighbouring tools update the entire model.

## Steps

1. Open **GSI → MEP** and find the **HVAC** panel. Use **Ductwork** for duct thickness, descriptions and unions. Use **Equipment** for schedule fields and device numbering.
2. Select two duct segments in the model. Choose segments of the same category so both expose a length value.
3. Click **Sum Parameters** in **HVAC** and choose **Entire selection**. Look for the length total. The separate button under **Plumbing / Fire** scans supported systems throughout the host project.

## Example

| Section | Panel | Select | Total |
| --- | --- | --- | --- |
| MEP | HVAC | 2 ducts | 5 m |

## Check your result

A 2 m duct and a 3 m duct should contribute **5 m** together.

## What to watch for

For a mechanical schedule, check system names and sort order first. Review the **Quantity** menu in **HVAC**, fill descriptions and use **GSI → Data → Schedules → Create Schedule**.

---

[← All tools](README.md) · [Sum Parameters →](sum-parameters.md)
