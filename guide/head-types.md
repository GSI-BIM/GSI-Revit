[All tools](README.md) · [Piping](README.md#piping) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/HeadTypes.png) Mixed Sprinkler Types

Find MEP spaces with multiple sprinkler family types.

**GSI → Piping → Fire protection → Mixed Sprinkler Types**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use placed sprinkler families in the host model.

## Steps

1. Run Mixed Sprinkler Types.
2. Review type names, type IDs and quantities in each listed space.
3. Select a row and click Show to inspect the reported item.

## Example

| Space | Action | Types | Section |
| --- | --- | --- | --- |
| S12 | Mixed Sprinkler Types | 2 | Piping |

## Check your result

Only spaces with at least two distinct sprinkler types are included.

## What to watch for

The grouping uses last-phase host assignments. Mixed products can be intentional and require visual review.

---

[← All tools](README.md) · [Riser Axes →](pipe-risers.md)
