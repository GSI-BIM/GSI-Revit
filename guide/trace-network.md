[All tools](README.md) · [Model](README.md#model) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/TraceNetwork.png) Trace Connections

Follow a physical MEP route across fittings and branches to its equipment boundaries.

**GSI → Model → Relationships → Trace Connections**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select one duct, pipe, conduit or cable tray. The trace starts from that run.

## Steps

1. Run Trace Connections.
2. Read each hop and its previous element ID.
3. Choose a branch or boundary and click Show.

## Example

| Start | Action | Hop 1 | Section |
| --- | --- | --- | --- |
| Pipe | Trace Connections | Elbow | Model |

## Check your result

A fitting connected directly to the starting pipe appears at hop 1. Its outgoing pipe appears at hop 2.

## What to watch for

Hops count connections, regardless of flow direction. Equipment ends a branch. A trace can stop at unreadable ports or the 10,000-item limit. Check the report heading.

---

[← All tools](README.md) · [Family Hierarchy →](family-tree.md)
