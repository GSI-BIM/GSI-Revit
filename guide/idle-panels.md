[All tools](README.md) · [Power](README.md#power) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/IdlePanels.png) Idle Panels

Find electrical equipment with no outgoing power circuits.

**GSI → Power → Equipment → Idle Panels**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project and check the modeling stage.

## Steps

1. Review panels without outgoing circuit loads.
2. Check whether each equipment item has an incoming circuit.
3. Select items for review or save CSV.

## Example

| Incoming | Action | Outgoing | Section |
| --- | --- | --- | --- |
| 1 | Idle Panels | 0 | Power |

## Check your result

A subpanel may have an incoming feeder but no branch circuits.

## What to watch for

Equipment with a Panel Name field can be intentional in this list. This is a connectivity report only.

---

[← All tools](README.md) · [Light Coverage →](light-coverage.md)
