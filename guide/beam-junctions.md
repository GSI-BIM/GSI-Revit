[All tools](README.md) · [Structure](README.md#structure) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/BeamJunctions.png) Framing Nodes

Find framing members whose axis endpoints are within 2 mm of one another in 3D.

**GSI → Structure → Framing → Framing Nodes**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select framing to compare within that set, or clear the selection to scan the host project.

## Steps

1. Review the count of endpoint pairs.
2. Follow the start or end reference to the other member ID.
3. Select the matching rows and click Show.

## Example

| End of | Action | Start of | Section |
| --- | --- | --- | --- |
| Beam 35 | Framing Nodes | Beam 68 | Structure |

## Check your result

Each member lists its neighbours at the matching ends.

## What to watch for

Proximity does not establish a Revit join. Midspan crossings are outside this check. Above 100,000 pairs, use a smaller selection.

---

[← All tools](README.md) · [Beam Slopes →](beam-slopes.md)
