[All tools](README.md) · [Model](README.md#model) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.8/Guide.html)

# ![](icons/LineLength.png) Line Length

Add up the lengths of selected detail or model curves. GSI copies the total in metres.

**GSI → Model → Measure → Line Length**

Hold **Shift** and click the command to read these steps in Revit without starting it.

[Watch the short video](video/line-length.mp4) · Recorded with an earlier English interface.

## Before you start

Draw two detail lines in a test view. Make one 2 m long and the other 3 m long.

## Steps

1. Hold **Ctrl** and select both lines. Select actual detail lines or model curves. Other selected objects are skipped.
2. Choose **GSI → Model → Measure → Line Length**. If you started with nothing selected, pick the curves when prompted and finish the selection.
3. Read the total, click **OK** and paste with **Ctrl+V**. GSI copies the numeric value automatically. Paste into an empty spreadsheet cell or a note.

## Example

| Select | Add | Total | Clipboard |
| --- | --- | --- | --- |
| 2 m line | 3 m line | 5.0 m | 5.0 |

## Check your result

The total is **5.0 m**. Pasting gives you **5.0**.

## What to watch for

If the total is too small, check which curves were selected. The result is rounded to one decimal place. If copying fails, free the clipboard and run the command again.

---

[← All tools](README.md) · [Sum Parameters →](sum-parameters.md)
