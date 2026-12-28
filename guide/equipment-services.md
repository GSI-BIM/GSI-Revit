[All tools](README.md) · [Systems](README.md#systems) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/EquipmentServices.png) Equipment Services

Review which services connect to the ports of a device.

**GSI → Systems → Ports → Equipment Services**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select mechanical equipment, plumbing fixtures, sprinklers or air terminals.

## Steps

1. Run Equipment Services.
2. Search by system name or equipment ID.
3. Inspect ports without systems or physical peers.

## Example

| Equipment | Action | Services | Section |
| --- | --- | --- | --- |
| AHU | Equipment Services | Supply, return | Systems |

## Check your result

An air handling unit can show separate supply and return ports with different system names.

## What to watch for

The report reads physical port references and assigned systems. A geometric connection can exist without a system. Electrical circuits are outside this check.

---

[← All tools](README.md) · [Length by System →](system-lengths.md)
