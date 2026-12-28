[All tools](README.md) · [Model](README.md#model) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/ParameterSearch.png) Find by Parameter

Search instance parameter values in the selection or the active view.

**GSI → Model → Selection → Find by Parameter**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select a test group, or clear the selection to look through the active view.

## Steps

1. Enter the parameter name exactly as Revit displays it.
2. Choose a match rule and enter search text if asked.
3. Pick the result rows and click Select or Show.

## Example

| Comments contain | Action | Match | Section |
| --- | --- | --- | --- |
| supply | Find by Parameter | Supply fan | Model |

## Check your result

Searching Comments for the word supply lists instances with matching comments, including Supply fan.

## What to watch for

Matching ignores text case. Use Is blank for an existing empty field and Parameter is absent to find instances without that field. Numeric searches use displayed text.

---

[← All tools](README.md) · [Select Workset →](workset-picker.md)
