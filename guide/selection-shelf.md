[All tools](README.md) · [Model](README.md#model) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SelectionShelf.png) Selection Shelf

Save a named selection and recall it in another view of the same open project.

**GSI → Model → Selection → Selection Shelf**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select the elements you want to revisit. For example, select three supply fans.

## Steps

1. Choose Save current selection and enter a name.
2. Open another view in this project.
3. Run Selection Shelf again and choose the saved name.

## Example

| Saved set | Action | Recalled | Section |
| --- | --- | --- | --- |
| Supply fans | Selection Shelf | 3 fans | Model |

## Check your result

Revit selects the surviving elements in that set. The count may include items outside the active view.

## What to watch for

Sets stay in memory for this open document. Closing the project clears them. Deleted elements are skipped.

---

[← All tools](README.md) · [Match Types →](select-type.md)
