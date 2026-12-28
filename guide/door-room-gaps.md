[All tools](README.md) · [Building](README.md#building) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/DoorRoomGaps.png) Door Room Gaps

Find interior doors whose room relationships need attention before room-based numbering.

**GSI → Building → Openings → Door Room Gaps**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. The check uses doors in walls classified as Interior.

## Steps

1. Choose a phase if prompted.
2. Review doors with one or both rooms missing or the same room on both sides.
3. Locate an affected door and inspect its host wall and room boundaries.

## Example

| From room | Action | To room | Section |
| --- | --- | --- | --- |
| 203 | Door Room Gaps | Missing | Building |

## Check your result

Rows show the affected side, assigned room numbers and host ID for existing and new interior doors.

## What to watch for

Verify wall function, linked rooms and intentional openings before adjusting boundaries.

---

[← All tools](README.md) · [Door Connections →](door-connections.md)
