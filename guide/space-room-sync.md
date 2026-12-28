[All tools](README.md) · [Mechanical](README.md#mechanical) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SpaceRoomSync.png) Room and Space

Find space numbers and names that disagree with associated room labels.

**GSI → Mechanical → Space loads → Room and Space**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Ensure the last host phase contains placed MEP spaces and room associations.

## Steps

1. Run Room and Space.
2. Compare each space with its associated room fields.
3. Review unresolved associations before changing names or numbers.

## Example

| Space | Action | Room | Section |
| --- | --- | --- | --- |
| Office 101 | Room and Space | Office 102 | Mechanical |

## Check your result

Spaces with conflicting names, numbers or missing links appear with the two labels.

## What to watch for

The comparison uses Revit association fields. It does not load linked models or make changes.

---

[← All tools](README.md) · [Space Occupancy →](space-occupancy.md)
