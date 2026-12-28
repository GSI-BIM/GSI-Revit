[All tools](README.md) · [Issue](README.md#issue) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/BorderGaps.png) Stamp Gaps

Check that a required title block text parameter is present and filled.

**GSI → Issue → Sheet data → Stamp Gaps**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Identify the instance parameter used by the title block family.

## Steps

1. Choose a parameter by name and ID.
2. Review missing fields and blank values separately.
3. Open each sheet to verify its title block.

## Example

| Required | Action | Status | Section |
| --- | --- | --- | --- |
| Package | Stamp Gaps | Blank | Issue |

## Check your result

The report identifies affected instances and sheets with no title block.

## What to watch for

A field with the same name and a different parameter ID is treated as missing.

---

[← All tools](README.md) · [Detail Numbers →](detail-sequence.md)
