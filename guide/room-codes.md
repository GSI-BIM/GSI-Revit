[All tools](README.md) · [Space](README.md#space) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RoomCodes.png) Room Number Rules

Check numbers against the expected prefix for one phase.

**GSI → Space → Room data → Room Number Rules**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a host project with enclosed rooms. Choose a phase when prompted.

## Steps

1. Run Room Number Rules.
2. Enter a required prefix such as L1-.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Prefix | Action | Found | Section |
| --- | --- | --- | --- |
| L1- | Room Number Rules | 101 | Space |

## Check your result

Numbers outside the prefix rule and numbers with outer spaces are listed.

## What to watch for

Matching is case sensitive. No renumbering is performed.

---

[← All tools](README.md) · [Fill Occupancy →](fill-occupancy.md)
