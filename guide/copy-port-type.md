[All tools](README.md) · [Issue](README.md#issue) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/CopyPortType.png) Match Viewport Type

Apply one existing viewport type across selected drawing sheets.

**GSI → Issue → Viewports → Match Viewport Type**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use a project with at least two viewport types already placed.

## Steps

1. Choose the viewport type to apply.
2. Compare current types and select the viewport rows to change.
3. Click Apply and inspect the title placement.

## Example

| Current | Action | New type | Section |
| --- | --- | --- | --- |
| No Title | Match Viewport Type | Title | Issue |

## Check your result

Selected instances adopt the chosen type without editing the type definition.

## What to watch for

Changing a type can affect its label, line and visible extents. Incompatible and grouped targets are skipped.

---

[← All tools](README.md) · [Viewport Overlap →](port-overlaps.md)
