[All tools](README.md) · [Issue](README.md#issue) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SyncIssueDate.png) Sync Issue Dates

Fill each sheet issue date from its own latest issued revision.

**GSI → Issue → Revisions → Sync Issue Dates**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Confirm that your office uses the last issued date for this sheet field.

## Steps

1. Run Sync Issue Dates.
2. Review each proposed date against the existing value.
3. Apply selected rows and check the title blocks.

## Example

| Issued date | Action | Sheet date | Section |
| --- | --- | --- | --- |
| 2026-08-14 | Sync Issue Dates | 2026-08-14 | Issue |

## Check your result

Each sheet uses its highest sequence issued revision.

## What to watch for

Drafts are ignored. Blank source dates are skipped. Calendar validity is not checked.

---

[← All tools](README.md) · [Set Credits →](sheet-credits.md)
