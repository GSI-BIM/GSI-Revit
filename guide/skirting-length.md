[All tools](README.md) · [Building](README.md#building) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SkirtingLength.png) Skirting Length

Estimate skirting from the room perimeter less door widths.

**GSI → Building → Rooms → Skirting Length**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select enclosed rooms or clear the selection to review the project.

## Steps

1. Choose a phase if prompted.
2. Check each perimeter and the door width deduction.
3. Review missing widths and export the results.

## Example

| Perimeter | Action | Less 0.9 m | Section |
| --- | --- | --- | --- |
| 18 m | Skirting Length | 17.1 m | Building |

## Check your result

Each room has a non-negative estimated length.

## What to watch for

Only host doors with matching room assignments contribute. Check open edges, links and special finishes separately.

---

[← All tools](README.md) · [Copy Room Finishes →](room-finish-kit.md)
