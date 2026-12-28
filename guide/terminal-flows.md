[All tools](README.md) · [Systems](README.md#systems) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/TerminalFlows.png) Terminal Flows

Sum recorded air terminal flows by displayed system name.

**GSI → Systems → Quantities → Terminal Flows**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select air terminals and verify their current Revit flow values.

## Steps

1. Review system totals in litres per second.
2. Choose a system or All groups.
3. Compare individual flows and the missing count.

## Example

| Terminals | Action | Total | Section |
| --- | --- | --- | --- |
| 40 + 60 L/s | Terminal Flows | 100 L/s | Systems |

## Check your result

Two terminals on the same system at 40 and 60 L/s total 100 L/s.

## What to watch for

This reads the built-in Flow parameter. Missing values are excluded. Zero values remain in the total. No balancing, diversity or pressure calculation is performed.

---

[← All tools](README.md) · [Run Elevations →](run-elevations.md)
