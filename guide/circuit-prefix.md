[All tools](README.md) · [Power](README.md#power) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/CircuitPrefix.png) Prefix Loads

Add a common prefix to power circuit load names.

**GSI → Power → Circuits → Prefix Loads**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a writable host project and decide on the exact prefix.

## Steps

1. Enter the prefix including any separator.
2. Review current and proposed load names.
3. Select the circuits to update and apply the changes.

## Example

| Original | Action | Load name | Section |
| --- | --- | --- | --- |
| Lighting | Prefix Loads | B1-Lighting | Power |

## Check your result

The prefix B1- changes Lighting to B1-Lighting.

## What to watch for

Blank names and names already starting with that prefix are ignored. Check the affected panel schedules.

---

[← All tools](README.md) · [Panel Directory →](panel-directory.md)
