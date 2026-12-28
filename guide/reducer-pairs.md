[All tools](README.md) · [Piping](README.md#piping) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/ReducerPairs.png) Reducer Sizes

Identify pipe fittings with two round end connectors of different diameters.

**GSI → Piping → Pipe coordination → Reducer Sizes**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the project containing the pipe network to inspect.

## Steps

1. Run Reducer Sizes.
2. Review each small and large port diameter and system name.
3. Select a row and click Show to inspect the reported item.

## Example

| Small | Action | Large | Section |
| --- | --- | --- | --- |
| 50 mm | Reducer Sizes | 80 mm | Piping |

## Check your result

Each fitting with two differing round pipe ends appears once.

## What to watch for

Connector geometry is used. The family may also turn or offset the route and the report does not infer direction.

---

[← All tools](README.md) · [Pipe Crossing Gaps →](pipe-crossings.md)
