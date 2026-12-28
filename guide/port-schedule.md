[All tools](README.md) · [Systems](README.md#systems) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PortSchedule.png) Port Schedule

Read connector locations and dimensions without opening the family editor.

**GSI → Systems → Ports → Port Schedule**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select runs, fittings or equipment with physical MEP ports.

## Steps

1. Run Port Schedule.
2. Compare the port ID, profile, connection state and XYZ coordinates.
3. Export the table or select a row to locate its owner.

## Example

| Pipe | Action | Table | Section |
| --- | --- | --- | --- |
| 2 ports | Port Schedule | 2 rows | Systems |

## Check your result

A two-ended pipe has a separate row for each readable end.

## What to watch for

Coordinates are millimetres from the internal origin. Port IDs are local to their owner. Electrical circuit links and other logical references are excluded.

---

[← All tools](README.md) · [Port Gaps →](port-gaps.md)
