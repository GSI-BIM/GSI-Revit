[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.2.0-preview.2/Guide.html)

# ![](icons/ElementIds.png) Write Element IDs

Store the current Revit element ID as searchable text in GSI_ElementId.

**GSI → Mode → General   /   Parameters → Write Element IDs**

[Download the 0:20 video example](https://github.com/GSI-BIM/GSI-Revit/raw/v0.2.0-preview.2/guide/video/write-element-ids.mp4) · English on-screen instructions, no audio.

## Before you start

Open a writable copy. This command starts a model-wide update as soon as you run it.

## Steps

1. Note one element’s ID in the host model. For a simple check, choose a model element you can edit, such as a duct.
2. Click **Write Element IDs** and let the batches finish. The command prepares the required field for eligible categories. A selection does not restrict the update.
3. Review the report and inspect **GSI_ElementId**. Use the element properties or a schedule containing the new field.

## Example

| Revit ID | Scope | Text field | Stored value |
| --- | --- | --- | --- |
| 12840 | Host model | GSI_ElementId | 12840 |

## Check your result

The stored text should match the element’s numeric Revit ID.

## What to watch for

Check worksharing ownership for skipped elements. Cancellation can leave completed batches in the model. Run again after copying or splitting elements that receive new IDs.

---

[← Lesson index](README.md) · [Write Floor →](write-floor.md)
