[All tools](README.md) · [Power](README.md#power) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PanelNames.png) Panel Names

Find empty and repeated electrical panel names.

**GSI → Power → Equipment → Panel Names**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use the host project. This report leaves names unchanged.

## Steps

1. Open the panel naming check.
2. Read each blank or repeated name and its count.
3. Select equipment to review the naming standard.

## Example

| Name | Action | Matches | Section |
| --- | --- | --- | --- |
| LP1 | Panel Names | 2 | Power |

## Check your result

LP1 and lp1 are reported as sharing a name.

## What to watch for

Case and outside spaces are ignored. Review intentional repeats across phases or design options.

---

[← All tools](README.md) · [Idle Panels →](idle-panels.md)
