[All tools](README.md) · [Structure](README.md#structure) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RebarPartition.png) Set Partition

Change the numbering partition on selected standard reinforcing bar sets.

**GSI → Structure → Reinforcement → Set Partition**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select standard Rebar or clear the selection to review all eligible sets in the host project.

## Steps

1. Enter a non-empty partition name.
2. Compare the old and proposed values in the preview.
3. Select only the intended rows and apply the changes.

## Example

| Original | Action | New | Section |
| --- | --- | --- | --- |
| Zone A | Set Partition | Zone B | Structure |

## Check your result

The selected sets use the new partition. Revit can update numbering in both partitions.

## What to watch for

Review affected schedules before saving. Unchanged, pinned, grouped and read-only instances are excluded. Undo once to reverse the batch.

---

[← All tools](README.md) · [Revision Matrix →](revision-matrix.md)
