[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.2.0-preview.2/Guide.html)

# ![](icons/Sorting.png) Sort Order

Write a numeric key that orders elements within schedule groups.

**GSI → Mode → HVAC   /   Parameters → Sort Order**

**GSI → Mode → Plumbing / Fire   /   Parameters → Sort Order**

[Download the 0:19 video example](https://github.com/GSI-BIM/GSI-Revit/raw/v0.2.0-preview.2/guide/video/sort-order.mp4) · English on-screen instructions, no audio.

## Before you start

Use a writable project copy. Pick the mode for the systems you want to process.

## Steps

1. Check **GSI_SystemName** on representative elements. Use **System Name** first if you plan to group the schedule by system.
2. Click **Sort Order** and let the model update finish. GSI ranks eligible categories and fitting types. HVAC also considers duct profiles.
3. Inspect **GSI_SortOrder** in a schedule. Group by GSI_SystemName, then sort by GSI_SortOrder. The preset in Create Schedule supplies these service fields.

## Example

| First sort | Run | Then sort | Result |
| --- | --- | --- | --- |
| System name | Sort Order | GSI_SortOrder | Grouped parts |

## Check your result

Check that similar components appear together within one system.

## What to watch for

The number is a sorting key and several items can share it. For missing keys, check the category, system assignment and report.

---

[← Lesson index](README.md) · [Quantity →](quantity.md)
