[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.2.0-preview.2/Guide.html)

# ![](icons/LinkManager.png) Load Links

Place local or Revit Server models by shared coordinates and control their worksets.

**GSI → Mode → General   /   Links → Load Links**

[Download the 0:20 video example](https://github.com/GSI-BIM/GSI-Revit/raw/v0.2.0-preview.2/guide/video/load-links.mp4) · English on-screen instructions, no audio.

## Before you start

Check shared coordinates first. Save a copy before reloading links because Revit may clear the undo history.

## Steps

1. Use **File Explorer** to add an RVT file. For Revit Server, browse to the models and click **Add selected**. Use **Project Links** to review existing links.
2. Check the host workset and linked workset rules. In a workshared file, choose a host workset such as **#ARCH** for the architectural link. Review **Assign host worksets** and **Create missing worksets**. Keep rooms and geometry you need loaded.
3. Set **Pin new links** and click **Load Links**. For existing links use **Assign Worksets** to update placed instances or **Apply close rules** to reload the listed links with the chosen rules.

## Example

| Source | Host workset | Placement | Check |
| --- | --- | --- | --- |
| ARCH.rvt | #ARCH | Pin new links | Grids align |

## Check your result

Check that the linked grids align with the host grids.

## What to watch for

If the model lands in the wrong place, review shared coordinates before trying again. **Remove from the list** only clears a queue entry.

---

[← Lesson index](README.md) · [Write Room →](write-room.md)
