[All tools](README.md) · [MEP](README.md#mep) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.9/Guide.html)

# ![](icons/ValveNumbering.png) Number Fire Dampers

Classify damper types and assign numbers to their instances.

**GSI → MEP → Equipment → Number Fire Dampers**

Hold **Shift** and click the command to read these steps in Revit without starting it.

[Watch the short video](video/number-fire-dampers.mp4) · Recorded with an earlier English interface.

## Before you start

Save the model under its permanent name. Assign one operator to the local project register and back it up.

## Steps

1. Select the damper families and click **Next**. Choose only the relevant duct accessory families. In **Set Damper Types**, assign **NO** for normally open, **NC** for normally closed or **SD** for smoke dampers.
2. Choose **Sequential** or **By system** and set a prefix. Try **FD-** for a sequential series. Review **Suffix** and **Append Parameters…**. Use **Done** to return to the preview.
3. Check **Keep formatting** and click **Apply**. Choose **Apply new format** only if existing numbers should change format. Verify all type assignments before writing.

## Example

| Family | Type code | Prefix | Verify |
| --- | --- | --- | --- |
| Fire damper | NC | FD- | Number + type |

## Check your result

Check **GSI_DamperType** and **GSI_DamperNumber** together.

## What to watch for

If Apply is disabled, assign a code to each listed type. **Clear Project Register…** erases local numbering history. Use it only for a deliberate reset.

---

[← All tools](README.md) · [Number Air Terminals →](number-air-terminals.md)
