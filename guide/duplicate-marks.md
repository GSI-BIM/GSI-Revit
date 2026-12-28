[All tools](README.md) · [QA](README.md#qa) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/DuplicateMarks.png) Repeated Marks

Find repeated nonempty Mark values within each model category.

**GSI → QA → Model checks → Repeated Marks**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Review the project’s naming rules. Repeated marks can be intentional across phases or design options.

## Steps

1. Run Repeated Marks.
2. Search the results for a mark such as AH-06.
3. Review matching IDs before editing any marks.

## Example

| Air terminals | Action | Matches | Section |
| --- | --- | --- | --- |
| AH-06 and ah-06 | Repeated Marks | 2 | QA |

## Check your result

Two air terminals marked AH-06 appear together. A door with the same mark is checked separately.

## What to watch for

The check ignores leading and trailing spaces and does not distinguish upper and lower case. Type Mark and blank Mark values are excluded.

---

[← All tools](README.md) · [Coincident Items →](coincident-items.md)
