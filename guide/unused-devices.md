[All tools](README.md) · [Power](README.md#power) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/UnusedDevices.png) Uncircuited Devices

Locate power-capable lighting and electrical fixtures outside power circuits.

**GSI → Power → Lighting and devices → Uncircuited Devices**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project with modeled power connectors.

## Steps

1. Run the device membership check.
2. Inspect fixtures with a power connector but no power circuit.
3. Select the devices or export the report.

## Example

| Type | Action | Uncircuited | Section |
| --- | --- | --- | --- |
| Outlet | Uncircuited Devices | 3 | Power |

## Check your result

An outlet with an unassigned power connector appears in the report.

## What to watch for

This checks membership per fixture. A fixture with any power circuit is excluded even if another port is open.

---

[← All tools](README.md) · [Raceway Lengths →](raceway-lengths.md)
