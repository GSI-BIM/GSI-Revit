[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.0-preview.1/Guide.html)

# ![](icons/RouteBetween.png) Route Between

Find one path with the fewest connections between two runs.

**GSI Systems → Routes → Route Between**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select exactly two runs in the host project. Fittings between them need not be selected.

## Steps

1. Run Route Between.
2. Read the numbered steps and the length of each run.
3. Select the route rows or save the list as CSV.

## Example

| Selected runs | Action | Path steps | Group |
| --- | --- | --- | --- |
| 2 | Route Between | 3 | Networks |

## Check your result

Two runs joined by one elbow produce three steps. The total covers the two runs.

## What to watch for

Connections count equally, so a path with fewer joins can be longer. Equipment stops the search. Up to 10,000 items can be explored.

---

[← Lesson index](README.md) · [Follow Branch →](branch-walk.md)
