[All tools](README.md) · [Building](README.md#building) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/OpeningData.png) Opening Data

Find incomplete door and window data before issuing an opening schedule.

**GSI → Building → Openings → Opening Data**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. The check includes existing and new openings in the phase you choose.

## Steps

1. Choose a phase if prompted.
2. Review missing marks and openings without built-in fire data where the host wall has a rating label.
3. Select the affected instances and confirm the requirements for each wall.

## Example

| Wall label | Action | Opening finding | Section |
| --- | --- | --- | --- |
| 60 min | Opening Data | No built-in fire rating | Building |

## Check your result

Only findings appear. A missing mark can be reported even without a wall host.

## What to watch for

A populated rating is a text value. Check custom fields and applicable requirements separately.

---

[← All tools](README.md) · [Door Room Gaps →](door-room-gaps.md)
