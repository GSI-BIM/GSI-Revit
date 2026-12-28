[All tools](README.md) · [Power](README.md#power) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PanelDirectory.png) Panel Directory

Review each host panel and its outgoing power circuits.

**GSI → Power → Equipment → Panel Directory**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use a host project containing electrical equipment.

## Steps

1. Open the directory and filter by panel name.
2. Check outgoing circuit counts and load names.
3. Select equipment or save the visible list as CSV.

## Example

| Panel | Action | Circuits | Section |
| --- | --- | --- | --- |
| DP1 | Panel Directory | 3 | Power |

## Check your result

A board supplying three circuits lists all three load names.

## What to watch for

The report includes equipment exposing a Panel Name field or feeding a power circuit. Space and spare rows are excluded.

---

[← All tools](README.md) · [Feeder Chain →](feeder-chain.md)
