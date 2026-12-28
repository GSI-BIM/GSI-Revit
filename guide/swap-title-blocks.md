[All tools](README.md) · [Sheets](README.md#sheets) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SwapTitleBlocks.png) Change Title Blocks

Replace one title block per sheet on a batch of drawings.

**GSI → Sheets → Issue → Change Title Blocks**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Save a test copy. Changing families can affect family-specific values. Check sheet sizes first.

## Steps

1. Choose a replacement title block type.
2. Select eligible sheets with a single unpinned title block.
3. Check the existing types and confirm.

## Example

| Previous type | Action | New type | Section |
| --- | --- | --- | --- |
| A1 Draft | Change Title Blocks | A1 Issue | Sheets |

## Check your result

The chosen title block appears on each target. Viewports keep their sheet coordinates.

## What to watch for

Sheets with grouped or multiple title blocks are excluded. Check labels and margins before printing.

---

[← All tools](README.md) · [Include Revision →](include-revision.md)
