[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.2.0-preview.2/Guide.html)

# ![](icons/DuctNaming.png) Duct Descriptions

Build GSI_Description from duct type comments, leakage class, thickness and size.

**GSI → Mode → HVAC   /   Parameters → Duct Descriptions**

[Download the 0:20 video example](https://github.com/GSI-BIM/GSI-Revit/raw/v0.2.0-preview.2/guide/video/duct-descriptions.mp4) · English on-screen instructions, no audio.

## Before you start

Check the duct type’s Type Comments, fill GSI_LeakageClass on the duct system and calculate GSI_DuctWallThickness first.

## Steps

1. Open **Duct Descriptions** and click **Refresh Preview**. Check a round and a rectangular example. A system value of B should appear as **leakage class B**.
2. Compare **Current** with **After recording**. Use **Skipped only** to diagnose incomplete data. Use **Reload Latest** if the shared project needs a refresh, then review the preview again.
3. Check the ready count and use the write button. The button starts with **Write down everything ready**. Search and table filters only change the display. All ready changes are written.

## Example

| Type comment | Air class | Preview | Description |
| --- | --- | --- | --- |
| Supply duct | B | 400 × 200 mm | leakage class B |

## Check your result

Look for the correct size and leakage class in **GSI_Description**.

## What to watch for

A missing type comment, missing leakage class or invalid thickness can block a description. Resolve skipped rows before another preview.

---

[← Lesson index](README.md) · [Create Schedule →](create-schedule.md)
