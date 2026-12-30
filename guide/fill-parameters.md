[All tools](README.md) · [Data](README.md#data) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.9/Guide.html)

# ![](icons/ParameterFill.png) Fill Parameters

Use rules to write up to six existing instance or type parameters.

**GSI → Data → Parameters → Fill Parameters**

Hold **Shift** and click the command to read these steps in Revit without starting it.

[Watch the short video](video/fill-parameters.mp4) · Recorded with an earlier English interface.

## Before you start

Work on a small selection first. Editing a type changes every instance of that type, even outside the selection.

## Steps

1. Choose the scope, categories, families and types. Use the current selection, active view or project. For this exercise choose two instances with a writable Comments field.
2. Click **Select a parameter** and choose **Instance**. Pick Comments. **Common to all selected elements** helps find a shared target. Choose **Type** only for deliberate type-wide changes. Add other targets as needed.
3. Use **Edit Rule**, set a value and confirm with **OK**. Try the text **Reviewed**. Choose **Fill Blanks** to preserve existing text or **Apply** to update matching targets. Review the result summary.

## Example

| Scope | Parameter | Rule | Empty cell |
| --- | --- | --- | --- |
| 2 instances | Comments | Fill Blanks | Reviewed |

## Check your result

With **Fill Blanks**, existing comments should stay intact.

## What to watch for

If a target is absent, narrow the scope and check that the parameter exists, is writable and belongs to the chosen instance or type. Check for grouped or borrowed elements.

---

[← All tools](README.md) · [Match Fields →](match-fields.md)
