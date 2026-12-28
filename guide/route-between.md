[All tools](README.md) · [Systems](README.md#systems) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RouteBetween.png) Route Between

Find one path with the fewest connections between two runs.

**GSI → Systems → Routes → Route Between**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select exactly two runs in the host project. Fittings between them need not be selected.

## Steps

1. Run Route Between.
2. Read the numbered steps and the length of each run.
3. Select the route rows or save the list as CSV.

## Example

| Selected runs | Action | Path steps | Section |
| --- | --- | --- | --- |
| 2 | Route Between | 3 | Systems |

## Check your result

Two runs joined by one elbow produce three steps. The total covers the two runs.

## What to watch for

Connections count equally, so a path with fewer joins can be longer. Equipment stops the search. Up to 10,000 items can be explored.

---

[← All tools](README.md) · [Follow Branch →](branch-walk.md)
