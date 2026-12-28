[All tools](README.md) · [Power](README.md#power) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PanelExceptions.png) Circuit Extents

Locate circuits spanning rooms or levels and loads on a different level from their board.

**GSI → Power → Circuits → Circuit Extents**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use a host model with power circuits and level assignments.

## Steps

1. Run Circuit Extents.
2. Check each reason against the circuit number and serving board.
3. Investigate the listed rooms and levels before editing the circuit.

## Example

| Panel | Action | Load | Section |
| --- | --- | --- | --- |
| Level 2 | Circuit Extents | Level 3 | Power |

## Check your result

One row per suspect circuit lists the room and floor distribution and any missing location data.

## What to watch for

Multi-room circuits and inter-floor feeders may be intentional. This report makes no electrical design judgement.

---

[← All tools](README.md) · [Circuit Members →](circuit-members.md)
