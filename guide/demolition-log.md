[All tools](README.md) · [Coordination](README.md#coordination) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/DemolitionLog.png) Demolition List

Compile the creation and demolition phases for removed objects.

**GSI → Coordination → Phasing → Demolition List**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Check the phase sequence in the host project.

## Steps

1. Run Demolition List.
2. Filter results by the removal phase.
3. Check creation and demolition together before exporting.

## Example

| Created | Action | Removed | Section |
| --- | --- | --- | --- |
| Existing | Demolition List | Phase 1 | Coordination |

## Check your result

One row per item with a demolition phase includes both phase names.

## What to watch for

Items created and removed within one phase are included.

---

[← All tools](README.md) · [Phase Order →](phase-sequence.md)
