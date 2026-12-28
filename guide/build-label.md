[All tools](README.md) · [Data](README.md#data) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/BuildLabel.png) Label Template

Build consistent text labels with prefixes, separators and repeated field values.

**GSI → Data → Text → Label Template**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select instances with editable destination text and at least one other text parameter.

## Steps

1. Choose the destination and enter a template containing {1} and optionally {2} and {3}.
2. Choose a field for each token used in the template.
3. Check complete labels in the preview and apply selected rows.

## Example

| Template | Action | Proposed label | Section |
| --- | --- | --- | --- |
| EQ-{1}-{2}/{3} | Label Template | EQ-N-L02/017 | Data |

## Check your result

Each token receives its field value on that instance. If any required value is missing, the instance is skipped.

## What to watch for

Reuse the same token to repeat a value. The destination cannot be a source.

---

[← All tools](README.md) · [Swap Fields →](swap-fields.md)
