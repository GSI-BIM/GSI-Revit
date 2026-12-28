[All tools](README.md) · [Coordination](README.md#coordination) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/WarningHotspots.png) Warning Hotspots

Prioritise elements involved in multiple persistent warnings.

**GSI → Coordination → Model checks → Warning Hotspots**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. This report reads project-wide data.

## Steps

1. Run Warning Hotspots.
2. Start with the largest warning counts.
3. Review distinct messages for the same object.

## Example

| Object | Action | Warnings | Section |
| --- | --- | --- | --- |
| 147 | Warning Hotspots | 4 | Coordination |

## Check your result

Objects mentioned by two or more warnings appear once.

## What to watch for

Related IDs are included. One warning contributes at most once to each object.

---

[← All tools](README.md) · [Mirrored Families →](mirrored-instances.md)
