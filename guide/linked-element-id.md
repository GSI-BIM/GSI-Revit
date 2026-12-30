[All tools](README.md) · [Model](README.md#model) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.8/Guide.html)

# ![](icons/LinkedElementId.png) Linked Element ID

Copy the ID of an element inside a loaded Revit link.

**GSI → Model → Links → Linked Element ID**

Hold **Shift** and click the command to read these steps in Revit without starting it.

[Watch the short video](video/linked-element-id.mp4) · Recorded with an earlier English interface.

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

Open that source model and use **GSI → QA → Coordination → Find by ID** to verify the wall.

## What to watch for

If the object is missing, check link visibility and loaded worksets. The copied ID belongs to the wall in the linked file, so using it in the host could return a different object.

---

[← All tools](README.md) · [Find by ID →](find-by-id.md)
