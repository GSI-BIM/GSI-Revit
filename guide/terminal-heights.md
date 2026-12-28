[All tools](README.md) · [Mechanical](README.md#mechanical) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/TerminalHeights.png) Terminal Height Spread

Find MEP spaces with air terminal insertion points at differing elevations.

**GSI → Mechanical → Air terminals → Terminal Height Spread**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a host project containing placed air terminals.

## Steps

1. Run Terminal Height Spread.
2. Review the minimum, maximum and spread of terminal heights.
3. Select a row and click Show to inspect the reported item.

## Example

| Low | Action | High | Section |
| --- | --- | --- | --- |
| 2800 mm | Terminal Height Spread | 3000 mm | Mechanical |

## Check your result

Each assigned space with multiple locations and a spread above 1 mm has a row.

## What to watch for

Heights use internal Z coordinates in the last phase. Different ceiling levels can be intentional.

---

[← All tools](README.md) · [Hydraulic Diameter →](hydraulic-size.md)
