[All tools](README.md) · [QA](README.md#qa) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/MissingSystems.png) Unassigned Runs

Find rigid and flexible pipes or ducts without a Revit system object.

**GSI → QA → Systems → Unassigned Runs**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project containing the MEP systems you want to inspect.

## Steps

1. Run Unassigned Runs.
2. Filter the report by category or name.
3. Inspect each connection and the assigned system.

## Example

| Element | Action | System object | Section |
| --- | --- | --- | --- |
| Duct | Unassigned Runs | Missing | QA |

## Check your result

A duct missing its system assignment appears even if a name is still displayed.

## What to watch for

Connected geometry alone does not establish a system assignment. Check system classification and equipment connections before changing the model.

---

[← All tools](README.md) · [Duct Velocity →](duct-velocity.md)
