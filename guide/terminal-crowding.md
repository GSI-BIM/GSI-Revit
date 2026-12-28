[All tools](README.md) · [Mechanical](README.md#mechanical) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/TerminalCrowding.png) Terminal Spacing

Locate pairs of terminal insertion points within 300 mm in three dimensions.

**GSI → Mechanical → Air terminals → Terminal Spacing**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a host project containing placed air terminals.

## Steps

1. Run Terminal Spacing.
2. Inspect adjacent terminal IDs and the nearest separation.
3. Select a row and click Show to inspect the reported item.

## Example

| Distance | Action | Pairs | Section |
| --- | --- | --- | --- |
| 120 mm | Terminal Spacing | 1 | Mechanical |

## Check your result

Each affected terminal appears once with its neighbour count and nearest matching ID.

## What to watch for

The test uses insertion points, including coincident points. Inspect the actual grilles for overlap.

---

[← All tools](README.md) · [Area per Terminal →](terminal-density.md)
