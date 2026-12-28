[All tools](README.md) · [Systems](README.md#systems) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RouteLoops.png) Route Loops

Locate the members of closed physical paths in a selection.

**GSI → Systems → Routes → Route Loops**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Include all runs, fittings and accessories around each proposed ring.

## Steps

1. Run Route Loops.
2. Check the owners and their neighbour counts.
3. Select the rows to inspect the rings in the model.

## Example

| Network | Action | Result | Section |
| --- | --- | --- | --- |
| Ring + spur | Route Loops | Ring only | Systems |

## Check your result

A ring with one dead-end branch returns the ring members only.

## What to watch for

This check uses physical owner connections in the selection. Equipment and parallel contacts between the same owners do not create extra paths. The limit is 10,000 supported items.

---

[← All tools](README.md) · [Level Crossings →](riser-crossings.md)
