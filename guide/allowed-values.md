[All tools](README.md) · [QA](README.md#qa) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/AllowedValues.png) Approved Values

Locate codes that fall outside your project standard.

**GSI → QA → Model checks → Approved Values**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select the instances to check, including any that might lack the required text field.

## Steps

1. Choose the instance text parameter.
2. Enter the approved values separated by commas.
3. Review outliers, blank values and instances missing the field. Select rows to locate them.

## Example

| Allowed | Action | Flagged | Section |
| --- | --- | --- | --- |
| N, E, S, W | Approved Values | North | QA |

## Check your result

The report distinguishes unavailable fields from blank and unapproved values.

## What to watch for

Letter case matters. Surrounding spaces are ignored.

---

[← All tools](README.md) · [Unique Codes →](unique-codes.md)
