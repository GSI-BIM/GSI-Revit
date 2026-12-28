[All tools](README.md) · [Data](README.md#data) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PadCodes.png) Pad Codes

Make numeric endings line up in a schedule without disturbing the prefix.

**GSI → Data → Text → Pad Codes**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select instances that store codes in an editable text field.

## Steps

1. Choose the code parameter.
2. Enter the minimum number of digits from 1 to 20.
3. Review the padded values and apply the desired rows.

## Example

| Before | Action | Three digits | Section |
| --- | --- | --- | --- |
| L2-D7 | Pad Codes | L2-D007 | Data |

## Check your result

Only the last run of digits changes. Longer numbers and endings without digits stay as they were.

## What to watch for

Check for existing codes with leading zeros before applying.

---

[← All tools](README.md) · [Label Template →](build-label.md)
