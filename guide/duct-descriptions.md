[All tools](README.md) · [MEP](README.md#mep) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.8/Guide.html)

# ![](icons/DuctNaming.png) Duct Descriptions

Build GSI_Description from duct type comments, leakage class, thickness and size.

**GSI → MEP → Ductwork → Duct Descriptions**

Hold **Shift** and click the command to read these steps in Revit without starting it.

[Watch the short video](video/duct-descriptions.mp4) · Recorded with an earlier English interface.

## Before you start

Check the duct type’s Type Comments, fill GSI_LeakageClass on the duct system and calculate GSI_DuctWallThickness first.

## Steps

1. Open **Duct Descriptions** and click **Refresh Preview**. Check a round and a rectangular example. A system value of B should appear as **leakage class B**.
2. Compare **Current** with **Proposed**. Use **Skipped only** to diagnose incomplete data. Use **Reload Latest** if the shared project needs a refresh, then review the preview again.
3. Check the ready count. Click **Write Changes**. Search and table filters only change the display. All ready changes are written.

## Example

| Type comment | Air class | Preview | Description |
| --- | --- | --- | --- |
| Supply duct | B | 400 × 200 mm | leakage class B |

## Check your result

Look for the correct size and leakage class in **GSI_Description**.

## What to watch for

A missing type comment, missing leakage class or invalid thickness can block a description. Resolve skipped rows before another preview.

---

[← All tools](README.md) · [Create Schedule →](create-schedule.md)
