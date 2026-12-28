[All tools](README.md) · [Data](README.md#data) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/MapValues.png) Remap Values

Update several legacy codes in one pass using an explicit replacement list.

**GSI → Data → Parameters → Remap Values**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select instances with a writable text field. Each source value must be unique in your mapping.

## Steps

1. Choose the field to update.
2. Enter old=new pairs separated by commas, such as A=B, B=C.
3. Check the proposed replacements and apply selected rows.

## Example

| Mapping | Action | Original A becomes | Section |
| --- | --- | --- | --- |
| A=B, B=C | Remap Values | B | Data |

## Check your result

Each original value is matched once with case preserved. Values outside the mapping remain unchanged.

## What to watch for

Commas and equals signs separate entries. Surrounding spaces in each entry are trimmed.

---

[← All tools](README.md) · [Fill by Priority →](fallback-text.md)
