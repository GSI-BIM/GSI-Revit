[All tools](README.md) · [Model](README.md#model) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.8/Guide.html)

# ![](icons/RvtExport.png) Export Models

Export RVT copies or Navisworks files from a model list.

**GSI → Model → Links → Export Models**

Hold **Shift** and click the command to read these steps in Revit without starting it.

[Watch the short video](video/export-models.mp4) · Recorded with an earlier English interface.

## Before you start

Use a separate output folder. Install a compatible Navisworks exporter for NWC output.

## Steps

1. In **Model catalog**, select files through **File Explorer**. You can also choose Revit Server models. For repeat jobs, use **Create Excel** or **Open Project** and review the Models sheet.
2. Review **Selected files** and choose a destination. Use **Export to…** for the output location when shown. Check **Preserve folder structure** for a folder export. Enable **Remove RVT links** only for a copy that should omit links. **Replace files** can overwrite existing local outputs.
3. For NWC, set **Also export NWC** and **NWC folder**. Start **Export**. For an RVT-only copy leave NWC off. Keep the source files unchanged. Allow the process to finish before opening the outputs.

## Example

| Input | Destination | Optional | Results |
| --- | --- | --- | --- |
| MEP.rvt | Issue 01 | Also export NWC | RVT + NWC |

## Check your result

Check **Results** and open a copy from the output folder.

## What to watch for

If an Excel list is stale, save and close the workbook and click **Reload Excel**. Use **Save Excel** for changes made in GSI. For skipped files check the export log, paths and permissions.

---

[← All tools](README.md) · [Files and settings →](reference.md)
