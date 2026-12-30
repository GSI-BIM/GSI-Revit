[All tools](README.md) · [Getting started](README.md#getting-started) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.9/Guide.html)

# ![](icons/RibbonModeTest.png) Drawings and checks

Find schedules, check the drawing set and trace an issue back to its model element.

Choose **GSI → Start → User Guide** to read this topic in Revit.

[Watch the short video](video/schedules-qa.mp4) · Recorded with an earlier English interface.

## Before you start

Open a project with a drawing sheet. Note a valid element ID in that project for the last step.

## Steps

1. Choose **GSI → Data → Schedules**. Use **Create Schedule** for a nine-column preset or **Schedule Builder** for a custom layout. On **GSI → Views**, use **Coordination → Unplaced Views** to check which printable views have no viewport.
2. Open **GSI → Sheets → Issue → Sheet Contents**. Search for a sheet number and review the views and schedules placed on it. Use **Sheet Audit** to investigate empty layouts or missing title blocks.
3. Open **GSI → QA → Coordination → Find by ID**. Paste the element ID, click **Find**, select the result and choose **Show** to locate it.

## Example

| Sheet | Check | Find by ID | Action |
| --- | --- | --- | --- |
| M-101 | Sheet Contents | 12840 | Show |

## Check your result

The highlighted object should match the ID and category in your issue notes.

## What to watch for

Use IDs from the open project. To locate an element inside a link by its ID, open the source model separately.

---

[← All tools](README.md) · [Find by ID →](find-by-id.md)
