[All tools](README.md) · [Model](README.md#model) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/InvertView.png) Invert Model Selection

Replace the selection with the other model items in the active view.

**GSI → Model → Selection → Invert Model Selection**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a plan, elevation, section or 3D view. Annotations are outside the scope.

## Steps

1. Select the model items to exclude.
2. Run Invert Model Selection.
3. Review the new selection before using it.

## Example

| Excluded | Action | Selected | Section |
| --- | --- | --- | --- |
| 2 of 8 | Invert Model Selection | 6 | Model |

## Check your result

In a view with eight eligible model items, selecting two leaves the other six selected.

## What to watch for

Revit’s view collector can include obscured items or elements outside the exact crop boundary. Check the selection filter for unexpected categories.

---

[← All tools](README.md) · [Find by Parameter →](parameter-search.md)
