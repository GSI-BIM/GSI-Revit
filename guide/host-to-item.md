[All tools](README.md) · [Manage](README.md#manage) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/HostToItem.png) Host to Item

Bring a host instance's text into the schedule of a hosted family.

**GSI → Manage → Parameters → Host to Item**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select hosted components in the active project. Their local hosts need a populated text parameter.

## Steps

1. Choose the host field to read.
2. Choose a writable component field to receive the text.
3. Check the host IDs and proposed values before applying the selected rows.

## Example

| Wall field | Action | Door field | Section |
| --- | --- | --- | --- |
| Zone = West | Host to Item | Host zone = West | Manage |

## Check your result

Components with no usable local host value are skipped. Existing target text can be replaced.

## What to watch for

This copies a snapshot. Run it again after changing hosts or host data.

---

[← All tools](README.md) · [Room to Item →](room-to-item.md)
