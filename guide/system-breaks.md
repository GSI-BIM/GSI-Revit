[All tools](README.md) · [Systems](README.md#systems) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SystemBreaks.png) System Continuity

Check connected ends for mismatched or absent system assignments.

**GSI → Systems → Routes → System Continuity**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use rigid ducts, pipes, accessories and fittings in the host model.

## Steps

1. Run System Continuity.
2. Compare the paired element IDs and system identities.
3. Inspect the connection in a suitable view.

## Example

| System A | Action | System B | Section |
| --- | --- | --- | --- |
| 122 | System Continuity | 134 | Systems |

## Check your result

Each item lists suspect physical connections to its neighbours.

## What to watch for

The check compares connector system IDs, not the displayed names. It ignores electrical circuits and unconnected ports.

---

[← All tools](README.md) · [Route Between →](route-between.md)
