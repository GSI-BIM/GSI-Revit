[All tools](README.md) · [MEP](README.md#mep) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.8/Guide.html)

# ![](icons/Sorting.png) Sort Order

Write a numeric key that orders elements within schedule groups.

**GSI → MEP → HVAC → Sort Order**

**GSI → MEP → Plumbing / Fire → Sort Order**

Hold **Shift** and click the command to read these steps in Revit without starting it.

[Watch the short video](video/sort-order.mp4) · Recorded with an earlier English interface.

## Before you start

Use a writable project copy. On **GSI → MEP**, choose the **HVAC** or **Plumbing / Fire** panel for the systems you want to process.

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

[← All tools](README.md) · [Quantity →](quantity.md)
