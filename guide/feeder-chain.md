[All tools](README.md) · [Power](README.md#power) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/FeederChain.png) Feeder Chain

Follow a panel back through the upstream power circuits in the model.

**GSI → Power → Equipment → Feeder Chain**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. Use a panel with a recorded supply connection.

## Steps

1. Select the downstream equipment in the list.
2. Read the upstream steps and circuit references.
3. Select rows to locate equipment or save a CSV.

## Example

| From | Action | Upstream | Section |
| --- | --- | --- | --- |
| LP1 | Feeder Chain | DP1 | Power |

## Check your result

A panel fed through a subpanel shows the two upstream steps.

## What to watch for

The list follows modeled power circuits only. Repeated equipment appears once. Check the actual supply separately.

---

[← All tools](README.md) · [Panel Schedules →](panel-schedules.md)
