[All tools](README.md) · [Model](README.md#model) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SelectType.png) Match Types

Select all instances of one or more sample types in the view or host project.

**GSI → Model → Selection → Match Types**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select examples of the exact types you want. A family can contain several types.

## Steps

1. Select a sample such as a 600 mm diffuser.
2. Choose Active view or Entire host project.
3. Check the selected count in Revit.

## Example

| Sample | Action | Selected | Section |
| --- | --- | --- | --- |
| 600 mm diffuser | Match Types | Same type | Model |

## Check your result

A 300 mm diffuser in the same family stays unselected if only the 600 mm type was sampled.

## What to watch for

Type IDs determine matches. This tool does not look inside linked models. Project-wide results can include elements outside your view.

---

[← All tools](README.md) · [Invert Model Selection →](invert-view.md)
