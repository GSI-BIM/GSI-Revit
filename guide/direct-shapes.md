[All tools](README.md) · [Health](README.md#health) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/DirectShapes.png) DirectShape Sources

Trace direct geometry back to its source application and external record.

**GSI → Health → Geometry → DirectShape Sources**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a project containing DirectShape instances, for example an imported coordination model.

## Steps

1. Run DirectShape Sources.
2. Filter by application or source data ID.
3. Click Save CSV to share the matching records.

## Example

| Source | Action | Record | Section |
| --- | --- | --- | --- |
| Importer | DirectShape Sources | P-420 | Health |

## Check your result

Each host DirectShape lists the creator string and data ID when supplied.

## What to watch for

Application IDs are optional. A blank ID alone does not indicate a defective element.

---

[← All tools](README.md) · [Model Text →](model-letters.md)
