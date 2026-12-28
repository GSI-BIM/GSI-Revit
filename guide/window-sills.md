[All tools](README.md) · [Building](README.md#building) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/WindowSills.png) Check Sill Heights

Find windows outside the intended sill height range.

**GSI → Building → Openings → Check Sill Heights**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select windows or clear the selection to inspect all host windows.

## Steps

1. Enter the target height above the level in millimetres.
2. Enter the permitted deviation in millimetres.
3. Locate the exceptions with Show.

## Example

| Target | Action | Flagged | Section |
| --- | --- | --- | --- |
| 900 ± 5 mm | Check Sill Heights | 915 mm | Building |

## Check your result

Windows outside the range and windows without a sill height appear in the list.

## What to watch for

This uses the built-in Sill Height field. A custom family may control the actual opening differently.

---

[← All tools](README.md) · [Opening Sizes →](opening-sizes.md)
