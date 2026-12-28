[All tools](README.md) · [Data](README.md#data) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/FallbackText.png) Fill by Priority

Fill missing data from a preferred field with a second field as backup.

**GSI → Data → Parameters → Fill by Priority**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select instances with a text destination and two possible source parameters.

## Steps

1. Choose the destination, then the preferred source.
2. Choose the backup source to use when the preferred field is absent or blank.
3. Review the proposed fills and apply the relevant rows.

## Example

| First choice | Action | Fallback | Section |
| --- | --- | --- | --- |
| Asset code | Fill by Priority | Legacy code | Data |

## Check your result

Only blank destinations with an available source receive a value.

## What to watch for

Use this when imported families carry the same information under different field names.

---

[← All tools](README.md) · [Pad Codes →](pad-codes.md)
