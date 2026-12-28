[All tools](README.md) · [Mechanical](README.md#mechanical) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SupplyDeficit.png) Supply Shortfall

Locate spaces with less actual supply air than specified or no actual flow value.

**GSI → Mechanical → Ventilation → Supply Shortfall**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Check the ventilation fields on the host MEP spaces before comparing flows.

## Steps

1. Run Supply Shortfall.
2. Inspect the missing rate and shortfall percentage.
3. Select a row and click Show to inspect the reported item.

## Example

| Design | Action | Actual | Section |
| --- | --- | --- | --- |
| 400 m³/h | Supply Shortfall | 350 m³/h | Mechanical |

## Check your result

Spaces meeting the requested supply rate are omitted.

## What to watch for

A missing actual field needs investigation. Only positive design values are compared.

---

[← All tools](README.md) · [Supply Air Changes →](air-changes.md)
