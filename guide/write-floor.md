[All tools](README.md) · [Data](README.md#data) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.8/Guide.html)

# ![](icons/WriteLevel.png) Write Floor

Label an element’s floor from the lowest point of its geometry.

**GSI → Data → Parameters → Write Floor**

Hold **Shift** and click the command to read these steps in Revit without starting it.

[Watch the short video](video/write-floor.mp4) · Recorded with an earlier English interface.

## Before you start

Check model elevations and decide which level names should appear in schedules. The reference level stays unchanged.

## Steps

1. Choose the categories and review the levels in elevation order.
2. Double-click a **GSI_Floor** label to edit it. For a sequence, select several rows, use **Edit Selected Rows** and enter **Floor {number:00}**. Review the numbering from the lowest row upwards. **Restore Revit Names** resets the labels.
3. Click **Apply** and inspect an element near a level. Check any element that spans more than one storey. GSI uses its bottom elevation to choose the label.

## Example

| Category | First label | Basis | GSI_Floor |
| --- | --- | --- | --- |
| Ducts | Floor 01 | Lowest point | Floor 01 |

## Check your result

An element based in the first band should show **Floor 01**.

## What to watch for

If a result looks one floor low, inspect the bottom of the geometry in section and review the level list. To change the actual reference level, use **GSI → QA → Engineering → Reassign Level** on supported elements.

---

[← All tools](README.md) · [Reassign Level →](reassign-level.md)
