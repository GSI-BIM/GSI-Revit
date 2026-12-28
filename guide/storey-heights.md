[All tools](README.md) · [Building](README.md#building) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/StoreyHeights.png) Storey Heights

Review vertical intervals between consecutive project levels.

**GSI → Building → Datums → Storey Heights**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Check which levels represent storeys in this project. All host levels are included.

## Steps

1. Run the tool and read the elevation list.
2. Compare the gap above each level.
3. Inspect zero or unexpectedly small intervals.

## Example

| Elevation | Action | Next gap | Section |
| --- | --- | --- | --- |
| 3.6 m | Storey Heights | 3600 mm | Building |

## Check your result

Heights are measured between neighbouring elevations relative to the project origin.

## What to watch for

Auxiliary levels can split a storey into several intervals. This is not a clear ceiling height measurement.

---

[← All tools](README.md) · [Grid Spacing →](grid-bays.md)
