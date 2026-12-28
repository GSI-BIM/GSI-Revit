[All tools](README.md) · [Views](README.md#views) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/AssignTemplate.png) Assign View Template

Link multiple compatible views to a shared template.

**GSI → Views → Standards → Assign View Template**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Review which parameters the template controls. It will replace any previous assignment.

## Steps

1. Choose the template to assign.
2. Select compatible independent views.
3. Check their current templates and confirm the replacement.

## Example

| Target | Action | Template | Section |
| --- | --- | --- | --- |
| Supply plan | Assign View Template | HVAC Issue | Views |

## Check your result

Each target lists the chosen template in its view properties.

## What to watch for

Views with dependencies and views already using the template are excluded. Check the view type for compatibility.

---

[← All tools](README.md) · [Match View Filters →](match-filters.md)
