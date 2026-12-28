[All tools](README.md) · [Data](README.md#data) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/JoinFields.png) Join Fields

Combine two instance fields into a single label.

**GSI → Data → Text → Join Fields**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select elements that have both fields and a writable text destination.

## Steps

1. Pick the fields in the order you want.
2. Enter a separator and choose the destination.
3. Review the labels and apply your selection.

## Example

| System and tag | Action | Result | Section |
| --- | --- | --- | --- |
| AHU / 07 | Join Fields | AHU-07 | Data |

## Check your result

The result uses one separator between non-empty values.

## What to watch for

Leave the separator empty to join codes without spaces.

---

[← All tools](README.md) · [Extract Text →](split-field.md)
