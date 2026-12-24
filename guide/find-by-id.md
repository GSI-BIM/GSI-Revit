[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.2.0-preview.2/Guide.html)

# ![](icons/FindById.png) Find by ID

Find one or more elements in the active project using their numeric Revit IDs.

**GSI → Mode → Schedules + QA   /   Review → Find by ID**

[Download the 0:20 video example](https://github.com/GSI-BIM/GSI-Revit/raw/v0.2.0-preview.2/guide/video/find-by-id.mp4) · English on-screen instructions, no audio.

## Before you start

Open the document that owns the IDs. Use IDs from a known object or an issue report.

## Steps

1. Click **Find by ID** and paste the list. Use commas, spaces or line breaks between numbers. Try **12840, 12841** only if they exist in your file.
2. Click **Find** and review the category for each match. Use **Only found** to hide missing entries. IDs must be positive integers. Repeats are reported separately.
3. Select matching rows and click **Show** or **Highlight**. Use **Show** to locate elements in a view, **Highlight** to select them, or **Copy ID** to reuse their IDs.

## Example

| IDs | Find | Choose | Show |
| --- | --- | --- | --- |
| 12840, 12841 | 2 matches | 12840 | Selected object |

## Check your result

Check the selected object against the category in the report.

## What to watch for

For missing entries, check the source model and whether elements were replaced. An ID obtained with Linked Element ID must be checked inside that link’s source file.

---

[← Lesson index](README.md) · [Open Ends →](open-ends.md)
