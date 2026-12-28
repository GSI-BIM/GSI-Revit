[All tools](README.md) · [Coordination](README.md#coordination) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/CadSources.png) CAD Source Files

Check stored paths and instance counts for placed CAD source types.

**GSI → Coordination → CAD files → CAD Source Files**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. This report reads project-wide data.

## Steps

1. Run CAD Source Files.
2. Review source types and their placement counts.
3. Check the recorded paths before relocating files.

## Example

| Type | Action | Instances | Section |
| --- | --- | --- | --- |
| Site.dwg | CAD Source Files | 2 | Coordination |

## Check your result

Each used CAD type appears once with its available path.

## What to watch for

Embedded imports can lack a source path. Files are not opened or checked on disk.

---

[← All tools](README.md) · [CAD Layers →](cad-layers.md)
