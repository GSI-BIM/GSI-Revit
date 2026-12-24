[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.2.0-preview.2/Guide.html)

# ![](icons/RebindLevel.png) Reassign Level

Change the reference level of rigid ducts, pipes and cable trays using their bottom elevation.

**GSI → Mode → Schedules + QA   /   Review → Reassign Level**

[Download the 0:22 video example](https://github.com/GSI-BIM/GSI-Revit/raw/v0.2.0-preview.2/guide/video/reassign-level.mp4) · English on-screen instructions, no audio.

## Before you start

Save a copy and select one run first. This changes the actual reference level. Use Write Floor if you only need a text label.

## Steps

1. Select the scope and mark the levels that count as floors. Choose only the intended building storeys. Exclude incidental datums, such as ceiling levels, from the floor list.
2. Click **Preview** and compare **Before** and **Proposed**. Review the element IDs and bottom elevations. Leave only the intended rows checked. Confirm the total selected count across filters.
3. Confirm the reassignment with the count button. The button can read **Re-tie** followed by the count. Inspect the results and compare elevations and connections before saving.

## Example

| Before | Proposed | Confirm | Check |
| --- | --- | --- | --- |
| Level 01 | Level 02 | 1 element | Same position |

## Check your result

Verify the new reference level and the original physical position.

## What to watch for

For an unexpected level, check the lowest point, selected levels and scope. If geometry or connectivity differs from the intended result, undo the change before continuing.

---

[← Lesson index](README.md) · [Write Floor →](write-floor.md)
