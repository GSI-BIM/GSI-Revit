[All tools](README.md) · [MEP](README.md#mep) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.9/Guide.html)

# ![](icons/AirTerminalNumbering.png) Number Air Terminals

Assign terminal identifiers in a continuous or system-based series.

**GSI → MEP → Equipment → Number Air Terminals**

Hold **Shift** and click the command to read these steps in Revit without starting it.

[Watch the short video](video/number-air-terminals.mp4) · Recorded with an earlier English interface.

## Before you start

Save the project first. Use one operator and keep a backup of the local air terminal register.

## Steps

1. Choose the terminal families and click **Next**. Review the included types. For a first exercise choose a single diffuser family.
2. Choose **Sequential** or **By system** and review the example. Try the prefix **AT-** and a blank suffix. **Append Parameters…** lets you add fields, change their order and set a separator.
3. Choose **Keep formatting** and click **Apply**. Use **Apply new format** only for an intentional change to existing number formats.

## Example

| Family | Series | Prefix | Inspect |
| --- | --- | --- | --- |
| Diffusers | Sequential | AT- | 2 unique IDs |

## Check your result

Check two instances for distinct **GSI_AirTerminalNumber** values.

## What to watch for

For unexpected numbering, check family selection, system assignment, project identity and the local register. **Clear Project Register…** removes local history.

---

[← All tools](README.md) · [Asset Marks →](room-asset-marks.md)
