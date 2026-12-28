[All tools](README.md) · [Mechanical](README.md#mechanical) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/TerminalDensity.png) Area per Terminal

Compare host space areas against the number of assigned air terminals.

**GSI → Mechanical → Air terminals → Area per Terminal**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a host project containing placed air terminals.

## Steps

1. Run Area per Terminal.
2. Filter by space number and check the device count.
3. Click Save CSV to export the visible results.

## Example

| Area | Action | Devices | Section |
| --- | --- | --- | --- |
| 80 m² | Area per Terminal | 4 | Mechanical |

## Check your result

Each occupied group shows the area divided by the number of its air terminals.

## What to watch for

This counts supply, return and exhaust terminals together in the last phase. Spaces without terminals are excluded.

---

[← All tools](README.md) · [Terminal Height Spread →](terminal-heights.md)
