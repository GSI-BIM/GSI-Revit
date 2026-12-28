[All tools](README.md) · [Issue](README.md#issue) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RevisionOrder.png) Revision Order

Locate malformed revision dates and dates running backwards in project sequence.

**GSI → Issue → Revisions → Revision Order**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Identify the expected project date format.

## Steps

1. Choose a date pattern.
2. Review invalid dates and references to later calendar dates.
3. Confirm each flagged sequence against the issue register.

## Example

| Previous | Action | Flagged | Section |
| --- | --- | --- | --- |
| 2026-10-12 | Revision Order | 2026-10-02 | Issue |

## Check your result

Each valid date is compared with the latest valid earlier entry.

## What to watch for

Equal dates are allowed. Draft revisions are included and abbreviated month names use English.

---

[← All tools](README.md) · [Sync Issue Dates →](sync-issue-date.md)
