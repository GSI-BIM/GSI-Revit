[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.2.0-preview.2/Guide.html)

# ![](icons/DuctInsulationArea.png) Insulation Area

Calculate external insulation area for rigid ducts and fittings and write it to a chosen field.

**GSI → Mode → Schedules + QA   /   Review → Insulation Area**

[Download the 0:20 video example](https://github.com/GSI-BIM/GSI-Revit/raw/v0.2.0-preview.2/guide/video/insulation-area.mp4) · English on-screen instructions, no audio.

## Before you start

Prepare a writable instance parameter of type Area, Number or Text on duct insulation. Save a copy before overwriting existing values.

## Steps

1. Choose the scope and destination parameter. Choose **Fill in only empty values** to preserve existing entries. Start with insulation on a single straight run.
2. Click **Calculate** and review geometry and factors. Straight runs use the outer perimeter and length. Fittings use exposed outer faces. The section factor is based on bare duct size and already includes an allowance.
3. Check the proposed area and click **Apply**. Review the count, skipped cases and resulting values. Avoid adding the same allowance in the schedule.

## Example

| Scope | Geometry | Allowance | Output |
| --- | --- | --- | --- |
| 1 insulated run | Perimeter × length | Factor once | Area in m² |

## Check your result

Compare one straight run with outside perimeter × length × factor.

## What to watch for

If no target is available, check the category and instance binding. Ambiguous fitting factors can leave a row for review only. Investigate skipped cases before using the total.

---

[← Lesson index](README.md) · [Files and settings →](reference.md)
