[All tools](README.md) · [QA](README.md#qa) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/UniqueCodes.png) Unique Codes

Catch conflicting identifiers and blanks before issuing a schedule.

**GSI → QA → Model checks → Unique Codes**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select every instance that shares the numbering system.

## Steps

1. Choose the text field that should contain a unique value.
2. Review repeated codes and their occurrence counts.
3. Select related rows together to inspect the conflicting instances.

## Example

| Codes | Action | Flagged | Section |
| --- | --- | --- | --- |
| A-12, a-12, A-13 | Unique Codes | Both A-12 variants | QA |

## Check your result

The report includes every occurrence of repeated values, blank entries and missing fields.

## What to watch for

Comparison ignores case and outer spaces. Unselected instances do not participate.

---

[← All tools](README.md) · [Code Gaps →](sequence-holes.md)
