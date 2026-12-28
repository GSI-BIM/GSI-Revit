[All tools](README.md) · [Systems](README.md#systems) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RouteIslands.png) Route Islands

Separate the selected network into connected groups.

**GSI → Systems → Routes → Route Islands**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select runs with their intermediate fittings and accessories in the host model.

## Steps

1. Run Route Islands.
2. Compare group sizes and neighbour counts.
3. Search for an island number and inspect its members.

## Example

| Stacks | Action | Islands | Section |
| --- | --- | --- | --- |
| 2 separate | Route Islands | 2 | Systems |

## Check your result

Two disconnected stacks form two groups if all pieces of each stack were selected.

## What to watch for

Equipment and unselected elements cannot connect groups. An omitted elbow can split one actual route into two groups. Limit the selection to 10,000 supported items.

---

[← All tools](README.md) · [Route Loops →](route-loops.md)
