[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.0-preview.1/Guide.html)

# ![](icons/JunctionMap.png) Junction Map

Find branch points and read the IDs of attached elements.

**GSI Systems → Ports → Junction Map**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select runs and fittings in the network area you want to inspect.

## Steps

1. Run Junction Map.
2. Compare the port count with the number of neighbouring owners.
3. Use the IDs to inspect individual outlets.

## Example

| Tee ports | Action | Neighbours | Group |
| --- | --- | --- | --- |
| 3 | Junction Map | 2 | Networks |

## Check your result

A three-port tee with only two neighbours still appears in the list.

## What to watch for

A junction needs at least three physical ports or three distinct neighbours. Neighbour counts can include equipment outside the selection. An owner can occupy several ports.

---

[← Lesson index](README.md) · [Equipment Services →](equipment-services.md)
