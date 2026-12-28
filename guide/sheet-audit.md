[All tools](README.md) · [Sheets](README.md#sheets) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SheetAudit.png) Sheet Audit

Flag missing or extra title blocks, empty layouts and viewport boxes outside sheet bounds.

**GSI → Sheets → Issue → Sheet Audit**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the project to review all drawing sheets. Placeholders are excluded.

## Steps

1. Run the report and read the issue count.
2. Review the findings for each sheet number.
3. Select one sheet and choose Show to inspect the issue.

## Example

| Title blocks | Action | Finding | Section |
| --- | --- | --- | --- |
| 0 | Sheet Audit | Missing block | Sheets |

## Check your result

Rows identify sheets with layout conditions that merit a visual check.

## What to watch for

Text-only sheets may be intentional. Viewport bounds exclude labels, so check label clearance separately.

---

[← All tools](README.md) · [Sheet Contents →](sheet-index.md)
