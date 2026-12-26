[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.3.0-preview.1/Guide.html)

# ![](icons/RoomContents.png) Room Contents

List family instances assigned to architectural rooms in the host project.

**GSI Model → Selection → Room Contents**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use placed, enclosed host rooms. Select rooms first or choose them in the list.

## Steps

1. Pick the rooms and click Use selected if prompted.
2. Search by room number or family name.
3. Select the rows or save the filtered list as CSV.

## Example

| Room | Action | Assigned item | Group |
| --- | --- | --- | --- |
| 204 | Room Contents | Chair | Select |

## Check your result

A chair assigned to room 204 appears with its room number and phase.

## What to watch for

The tool uses Revit’s room assignment for the room phase. Linked rooms, spaces and doors that only have From Room or To Room data may need a separate check.

---

[← Lesson index](README.md) · [Trace Connections →](trace-network.md)
