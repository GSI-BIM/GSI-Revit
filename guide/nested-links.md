[All tools](README.md) · [Coordination](README.md#coordination) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/NestedLinks.png) Nested Link Paths

Trace nested Revit link types up to their parent types.

**GSI → Coordination → Linked models → Nested Link Paths**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. This report reads project-wide data.

## Steps

1. Run Nested Link Paths.
2. Locate a nested link type.
3. Follow the chain from the immediate parent outward.

## Example

| Child | Action | Parent | Section |
| --- | --- | --- | --- |
| Interiors | Nested Link Paths | Architecture | Coordination |

## Check your result

The ancestry appears in order with a notice for any missing parent.

## What to watch for

Multiple placements of one type share the same type ancestry.

---

[← All tools](README.md) · [Link Phase Names →](link-phases.md)
