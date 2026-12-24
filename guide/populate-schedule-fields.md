[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.2.0-preview.2/Guide.html)

# ![](icons/SpecFill.png) Populate Schedule Fields

Map ventilation and heating family data into the GSI schedule fields.

**GSI → Mode → HVAC   /   Parameters → Populate Schedule Fields**

[Download the 0:20 video example](https://github.com/GSI-BIM/GSI-Revit/raw/v0.2.0-preview.2/guide/video/populate-schedule-fields.mp4) · English on-screen instructions, no audio.

## Before you start

Start with one family whose type data you can verify. Back up existing schedule values before overwriting them.

## Steps

1. Select the scope, families and types to process. Inspect a representative type. A blank source description leads to a missing row in the preset schedule.
2. Use **Use Type Fields** to start the rules. Description, Type Mark, Model, Manufacturer, Mass and Type Comments map to GSI_Description, GSI_Mark, GSI_ProductCode, GSI_Manufacturer, GSI_Mass and GSI_Notes respectively. Choose a Mass source manually if it is ambiguous.
3. Review the rules, click **OK** and choose **Fill Blanks**. Use **Fill Missing Rules** to complete the rule set before confirming. Choose **Apply** if you intend to rewrite matching existing values.

## Example

| Family | Type Description | Write | GSI_Description |
| --- | --- | --- | --- |
| Fan type A | Supply fan | Fill Blanks | Supply fan |

## Check your result

A type description of **Supply fan** should appear in GSI_Description.

## What to watch for

If a family is missing from Create Schedule, inspect its GSI_Description. Check source fields and skipped writes before reapplying the rules.

---

[← Lesson index](README.md) · [Create Schedule →](create-schedule.md)
