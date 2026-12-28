[All tools](README.md) · [Building](README.md#building) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RoomFinishKit.png) Copy Room Finishes

Copy floor, wall, ceiling and base finish descriptions from a sample room.

**GSI → Building → Rooms → Copy Room Finishes**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Choose a room with the required finish descriptions. The tool searches the host project.

## Steps

1. Choose a phase if asked, then a sample room.
2. Pick target rooms and choose whether to replace existing text.
3. Review each field and apply selected rows.

## Example

| Sample floor | Action | Target floor | Section |
| --- | --- | --- | --- |
| Oak | Copy Room Finishes | Oak | Building |

## Check your result

Selected finish descriptions match the sample. Geometry is unchanged.

## What to watch for

Empty source fields never clear target text. Fill blanks only preserves existing descriptions.

---

[← All tools](README.md) · [Assign Department →](room-department.md)
