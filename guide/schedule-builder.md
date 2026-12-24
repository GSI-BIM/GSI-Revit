[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.2.0-preview.2/Guide.html)

# ![](icons/Specification.png) Schedule Builder

Make a custom schedule with your own field selection and column order.

**GSI → Mode → Schedules + QA   /   Schedules → Schedule Builder**

[Download the 0:20 video example](https://github.com/GSI-BIM/GSI-Revit/raw/v0.2.0-preview.2/guide/video/schedule-builder.mp4) · English on-screen instructions, no audio.

## Before you start

Choose a project with the required data. Decide whether you need a schedule or only new shared parameter bindings.

## Steps

1. Click **Refresh Fields** and search **Available Fields**. Select a field such as GSI_Description and click **Add →**. Add GSI_Quantity and GSI_Unit for this example.
2. Order the fields using the up and down arrows. For a combined column, click **Combine Parameters…**, name the column, add the components, review the preview and click **Save the field**.
3. Enter a unique title and click **Create Schedule**. Choose **Add Parameters to Model** if your goal is to bind the chosen shared fields without creating a schedule.

## Example

| Add | Then | Title | Result |
| --- | --- | --- | --- |
| GSI_Description | Quantity + Unit | Fan register | 3 columns |

## Check your result

Check that Description, Quantity and Unit appear in your chosen order.

## What to watch for

If creation is unavailable, refresh the catalog, select at least one field and check the schedule name. Review **Error Report…** if a definition conflicts with the project.

---

[← Lesson index](README.md) · [Import Excel →](import-excel.md)
