[All tools](README.md) · [Space](README.md#space) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RoomDuplicates.png) Repeated Room Numbers

Find repeated nonblank room numbers in one phase.

**GSI → Space → Room data → Repeated Room Numbers**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a host project with enclosed rooms. Choose a phase when prompted.

## Steps

1. Run Repeated Room Numbers.
2. Pick the room phase if prompted.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Number | Action | Copies | Section |
| --- | --- | --- | --- |
| 101 | Repeated Room Numbers | 2 | Space |

## Check your result

Each duplicate lists the other room IDs with the same number.

## What to watch for

Comparisons ignore case and outer spaces. Check design options.

---

[← All tools](README.md) · [Default Room Names →](room-names.md)
