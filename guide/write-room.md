[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.2.0-preview.2/Guide.html)

# ![](icons/WriteRoom.png) Write Room

Write room information from an architectural link to point-based host elements.

**GSI → Mode → General   /   Parameters → Write Room**

[Download the 0:20 video example](https://github.com/GSI-BIM/GSI-Revit/raw/v0.2.0-preview.2/guide/video/write-room.mp4) · English on-screen instructions, no audio.

## Before you start

Load a correctly positioned link with placed, enclosed rooms. Check room phases and the elevation of the host insertion points.

## Steps

1. Choose the architectural link and host categories. Start with one category, such as point-based equipment, so it is easy to verify an instance.
2. Click **Select Room Fields** and map the room data. Map Name to GSI_RoomName, Number to GSI_RoomNumber and your classification field to GSI_RoomType. Use **All Room Fields** for additional sources. Unmapped outputs retain their existing values.
3. Click **Apply** and review the skipped elements. Use **Temporary 3D view** when offered to inspect unresolved insertion points.

## Example

| Room source | Map | Equipment | GSI_RoomNumber |
| --- | --- | --- | --- |
| ARCH.rvt | Room Number | Inside 204 | 204 |

## Check your result

Equipment inside Room 204 should show **204** in GSI_RoomNumber.

## What to watch for

For an empty result, check the point against the room’s vertical limits and phase. Curve-based elements have no single insertion point for this tool.

---

[← Lesson index](README.md) · [Line Length →](line-length.md)
