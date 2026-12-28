[All tools](README.md) · [Space](README.md#space) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RoomIslands.png) Room Clusters

Identify separate groups of rooms connected by door chains.

**GSI → Space → Room access → Room Clusters**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a host project with enclosed rooms. Choose a phase when prompted.

## Steps

1. Run Room Clusters.
2. Use the cluster ID to inspect groups of connected rooms.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Cluster | Action | Rooms | Section |
| --- | --- | --- | --- |
| 2 | Room Clusters | 7 | Space |

## Check your result

Rooms in one connected component share a cluster ID and count.

## What to watch for

The graph excludes stair travel, passage openings and linked doors. It is not an egress check.

---

[← All tools](README.md) · [Windows per Room →](room-windows.md)
