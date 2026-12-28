[All tools](README.md) · [Power](README.md#power) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/StampCircuits.png) Stamp Circuits

Fill blank device Comments with panel names and circuit numbers.

**GSI → Power → Circuits → Stamp Circuits**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Check that the host model is writable. Existing comments stay unchanged.

## Steps

1. Open the preview of load terminals with blank Comments.
2. Compare panel and circuit references for each item.
3. Select the rows to stamp and apply the changes.

## Example

| Device | Action | Comments | Section |
| --- | --- | --- | --- |
| Outlet | Stamp Circuits | LP1 / 7 | Power |

## Check your result

A device on LP1 circuit 7 receives LP1 / 7 in Comments.

## What to watch for

Grouped items, missing or ambiguous circuit references and locked fields are skipped. Review the labels after circuit changes.

---

[← All tools](README.md) · [Prefix Loads →](circuit-prefix.md)
