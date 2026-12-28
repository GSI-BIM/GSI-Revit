[All tools](README.md) · [Structure](README.md#structure) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RebarInventory.png) Bar Inventory

Count reinforcement bars by type and inspect set quantities, shapes and partitions.

**GSI → Structure → Reinforcement → Bar Inventory**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select standard Rebar elements or clear the selection to include all standard Rebar in the host project.

## Steps

1. Review counts by type when several types are available.
2. Choose a type to open its reinforcement sets.
3. Compare actual quantities and partitions or export CSV.

## Example

| Positions | Action | Actual bars | Section |
| --- | --- | --- | --- |
| 10 | Bar Inventory | 8 | Structure |

## Check your result

A set with ten positions and two excluded end bars contributes eight bars.

## What to watch for

The tool reads Rebar instances only. Fabric sheets and system bars are outside its scope. Shape values depend on the element fields.

---

[← All tools](README.md) · [Rebar Hosts →](rebar-hosts.md)
