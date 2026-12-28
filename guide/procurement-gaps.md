[All tools](README.md) · [MEP](README.md#mep) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/ProcurementGaps.png) Purchase Check

Find incomplete and ambiguous product records before ordering building services equipment.

**GSI → MEP → Equipment → Purchase Check**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Check the built-in manufacturer, model and description fields on family types.

## Steps

1. Run Purchase Check.
2. Review missing fields and products with matching manufacturer and model combinations.
3. Export the results or locate the representative instance.

## Example

| Type | Action | Missing | Section |
| --- | --- | --- | --- |
| Valve | Purchase Check | Model | MEP |

## Check your result

Each flagged type shows affected quantity and the IDs of other types sharing its code.

## What to watch for

A matching product code may be intentional. Custom purchasing parameters are outside the check.

---

[← All tools](README.md) · [Propagate Parameter →](propagate-parameter.md)
