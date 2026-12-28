[All tools](README.md) · [View Control](README.md#view-control) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/AnnotationCrops.png) Annotation Crop

Check where annotation cropping is enabled and whether the model crop is active.

**GSI → View Control → Crop regions → Annotation Crop**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a project with annotated drawing views.

## Steps

1. Run Annotation Crop.
2. Filter for annotation on or annotation off.
3. Open a result and check labels near the crop edges.

## Example

| Annotation | Action | Model crop | Section |
| --- | --- | --- | --- |
| On | Annotation Crop | On | View Control |

## Check your result

Rows show the annotation flag together with the model crop state.

## What to watch for

This checks the setting. It does not detect individual clipped tags. Views without an annotation crop field are excluded.

---

[← All tools](README.md) · [Crop Borders →](crop-borders.md)
