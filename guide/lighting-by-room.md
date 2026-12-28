[All tools](README.md) · [Power](README.md#power) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/LightingByRoom.png) Lights by Room

Count lighting fixtures assigned to each host room.

**GSI → Power → Lighting and devices → Lights by Room**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Room relationships use the last project phase.

## Steps

1. Choose a room from the fixture totals.
2. Review the fixture rows and their room reference.
3. Select the lights or save the visible rows as CSV.

## Example

| Room | Action | Fixtures | Section |
| --- | --- | --- | --- |
| 205 | Lights by Room | 6 | Power |

## Check your result

Two rooms with the same number have separate groups by element ID.

## What to watch for

Rooms without fixtures are omitted. Linked rooms and MEP spaces are outside this check.

---

[← All tools](README.md) · [Device Heights →](device-heights.md)
