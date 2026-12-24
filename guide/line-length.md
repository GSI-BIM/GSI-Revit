[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.2.0-preview.2/Guide.html)

# ![](icons/LineLength.png) Line Length

Measure several detail or model curves and copy their total in metres.

**GSI → Mode → General   /   Parameters → Line Length**

[Download the 0:20 video example](https://github.com/GSI-BIM/GSI-Revit/raw/v0.2.0-preview.2/guide/video/line-length.mp4) · English on-screen instructions, no audio.

## Before you start

Open a test view. For this exercise, draw one 2 m detail line and one 3 m detail line.

## Steps

1. Hold **Ctrl** and select both lines. Select actual detail lines or model curves. Other selected objects are skipped.
2. On the **GSI** tab, click **Line Length**. If you started with nothing selected, pick the curves when prompted and finish the selection.
3. Read the total, click **OK** and paste with **Ctrl+V**. GSI copies the numeric value automatically. Paste into an empty spreadsheet cell or a note.

## Example

| Select | Add | Total | Clipboard |
| --- | --- | --- | --- |
| 2 m line | 3 m line | 5.0 m | 5.0 |

## Check your result

The two lines total **5.0 m**. The clipboard contains the number.

## What to watch for

If the total is too small, check which curves were selected. The result is rounded to one decimal place. If copying fails, free the clipboard and run the command again.

---

[← Lesson index](README.md) · [Sum Parameters →](sum-parameters.md)
