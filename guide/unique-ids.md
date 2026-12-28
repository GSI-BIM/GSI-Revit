[All tools](README.md) · [Coordination](README.md#coordination) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/UniqueIds.png) Persistent IDs

Export persistent Revit UniqueId strings for selected host elements.

**GSI → Coordination → Model checks → Persistent IDs**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select host elements before starting.

## Steps

1. Run Persistent IDs.
2. Confirm that the reported element IDs match the selection.
3. Use Save CSV to keep the persistent IDs.

## Example

| Selection | Action | Rows | Section |
| --- | --- | --- | --- |
| 4 | Persistent IDs | 4 | Coordination |

## Check your result

Each selected host element has its own UniqueId in the report.

## What to watch for

Keep the document identity with the export. UniqueId is not an IFC GlobalId.

---

[← All tools](README.md) · [Files and settings →](reference.md)
