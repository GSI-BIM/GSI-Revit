[All tools](README.md) · [Mechanical](README.md#mechanical) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/TerminalFlowGaps.png) Silent Terminals

Find air terminals whose recorded flow is blank, zero or negative.

**GSI → Mechanical → Air terminals → Silent Terminals**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a host project containing placed air terminals.

## Steps

1. Run Silent Terminals.
2. Separate unavailable data from explicit zero readings.
3. Click Save CSV to export the visible results.

## Example

| Terminal | Action | Flow | Section |
| --- | --- | --- | --- |
| AT-1 | Silent Terminals | 0 m³/h | Mechanical |

## Check your result

Only terminals missing a positive flow are listed with their systems.

## What to watch for

Check direction conventions and unused equipment before treating a negative value as an error.

---

[← All tools](README.md) · [Terminal Spacing →](terminal-crowding.md)
