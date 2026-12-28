[All tools](README.md) · [QA](README.md#qa) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SequenceHoles.png) Code Gaps

Find missing internal ranges within several prefixed number series.

**GSI → QA → Model checks → Code Gaps**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select the complete set of instances for the sequences you want to inspect.

## Steps

1. Choose a field whose codes end in 1 to 18 digits.
2. Review each missing range and its size.
3. Select a range row to locate the next existing code in the model.

## Example

| Existing codes | Action | Missing codes | Section |
| --- | --- | --- | --- |
| D-006, D-010 | Code Gaps | D-007 through D-009 | QA |

## Check your result

Prefixes are compared without case. Blank and unreadable codes have separate rows.

## What to watch for

The first and last codes bound each series. Leading and trailing omissions require a known numbering plan.

---

[← All tools](README.md) · [Review Warnings →](warning-review.md)
