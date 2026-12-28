[All tools](README.md) · [Space](README.md#space) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/FinishGaps.png) Missing Room Finishes

Find missing floor, ceiling, wall and base finish entries.

**GSI → Space → Room finishes → Missing Room Finishes**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a host project with enclosed rooms. Choose a phase when prompted.

## Steps

1. Run Missing Room Finishes.
2. Review each room and the names of its missing fields.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Room | Action | Missing | Section |
| --- | --- | --- | --- |
| 107 | Missing Room Finishes | Base | Space |

## Check your result

Only rooms with at least one blank finish are shown.

## What to watch for

A populated description does not verify material assignments.

---

[← All tools](README.md) · [Floor Finish Totals →](floor-finish-areas.md)
