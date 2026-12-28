[All tools](README.md) · [Space](README.md#space) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/FinishConflicts.png) Finish Conflicts

Catch inconsistent finish specifications in rooms with the same name.

**GSI → Space → Room finishes → Finish Conflicts**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. This check uses placed, enclosed rooms in the chosen phase.

## Steps

1. Choose a phase if the project has several.
2. Compare the differing floor, wall, ceiling and base fields for each repeated room name.
3. Select a set of rooms to confirm which differences are intentional.

## Example

| Room group | Action | Different floors | Section |
| --- | --- | --- | --- |
| Office | Finish Conflicts | Carpet and vinyl | Space |

## Check your result

Each affected room shows the conflicting fields, including blanks where another room has a value.

## What to watch for

Differences in case or surrounding spaces are ignored. A shared name does not guarantee identical finishes.

---

[← All tools](README.md) · [Missing Room Finishes →](finish-gaps.md)
