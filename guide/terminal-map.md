[All tools](README.md) · [Mechanical](README.md#mechanical) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/TerminalMap.png) Terminal Assignments

Trace air terminals to their MEP spaces and displayed duct systems.

**GSI → Mechanical → Air terminals → Terminal Assignments**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a host project containing placed air terminals.

## Steps

1. Run Terminal Assignments.
2. Search by space number or look for unassigned devices.
3. Select a row and click Show to inspect the reported item.

## Example

| Space | Action | System | Section |
| --- | --- | --- | --- |
| S101 | Terminal Assignments | SA-1 | Mechanical |

## Check your result

Each terminal lists the host space, system text and recorded flow.

## What to watch for

The last host phase is used. Check the family calculation point near ceilings and boundaries.

---

[← All tools](README.md) · [Silent Terminals →](terminal-flow-gaps.md)
