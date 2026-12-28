[All tools](README.md) · [QA](README.md#qa) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/CoincidentItems.png) Coincident Items

Flag same-type family insertion points and rigid MEP endpoints that coincide within 1 mm.

**GSI → QA → Model checks → Coincident Items**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

The check scans point-based families and straight rigid ducts, pipes, conduits and cable trays in the host model.

## Steps

1. Run Coincident Items.
2. Use the partner ID in Details to locate the other item.
3. Compare phase, option, size and orientation in Revit.

## Example

| Same type | Action | End gap | Section |
| --- | --- | --- | --- |
| Two pipes | Coincident Items | 0.5 mm | QA |

## Check your result

Two same-type pipes with matching endpoints are flagged even if they were drawn in opposite directions.

## What to watch for

Each candidate lists one matching neighbour. Overlapping reference points can be intentional. The check does not compare solid geometry or remove elements.

---

[← All tools](README.md) · [Dimension Overrides →](dimension-overrides.md)
