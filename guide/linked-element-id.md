[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.2.0-preview.2/Guide.html)

# ![](icons/LinkedElementId.png) Linked Element ID

Copy the ID of an element inside a loaded Revit link.

**GSI → Mode → General   /   Links → Linked Element ID**

[Download the 0:22 video example](https://github.com/GSI-BIM/GSI-Revit/raw/v0.2.0-preview.2/guide/video/linked-element-id.mp4) · English on-screen instructions, no audio.

## Before you start

Open a host view where the linked object is visible and selectable.

## Steps

1. Click **Linked Element ID** and point at the linked object.
2. Pick the object inside the link once. For example, point at a wall in the architectural model. Press **Esc** to cancel without picking.
3. Paste the copied ID into your issue notes. Record the source model alongside the number. IDs are local to each document.

## Example

| Host | Linked wall | Clipboard | Find in |
| --- | --- | --- | --- |
| MEP.rvt | ARCH.rvt | 12840 | ARCH.rvt |

## Check your result

Open that source model and use **Find by ID** to verify the wall.

## What to watch for

If the object is missing, check link visibility and loaded worksets. The copied ID belongs to the wall in the linked file, so using it in the host could return a different object.

---

[← Lesson index](README.md) · [Find by ID →](find-by-id.md)
