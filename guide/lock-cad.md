[All tools](README.md) · [Coordination](README.md#coordination) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/LockCad.png) Pin CAD

Pin ungrouped CAD placements without changing their source files.

**GSI → Coordination → CAD files → Pin CAD**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a writable project and confirm the intended positions first.

## Steps

1. Run Pin CAD.
2. Review the CAD type and owning view for every row.
3. Select the placements to pin and confirm.

## Example

| Before | Action | After | Section |
| --- | --- | --- | --- |
| Unpinned | Pin CAD | Pinned | Coordination |

## Check your result

Only checked instances become pinned.

## What to watch for

Already pinned and grouped instances are excluded. No files are reloaded.

---

[← All tools](README.md) · [Nested Link Paths →](nested-links.md)
