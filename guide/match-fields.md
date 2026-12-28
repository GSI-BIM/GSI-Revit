[All tools](README.md) · [Data](README.md#data) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/MatchFields.png) Match Fields

Copy several instance text values from one approved example to other selected instances.

**GSI → Data → Parameters → Match Fields**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select the example and its targets together. They need matching text parameter IDs and names.

## Steps

1. Choose the reference instance by name and ID.
2. Select one or more populated fields from the reference.
3. Review each proposed field change and apply the rows you want.

## Example

| Reference | Action | Copied fields | Section |
| --- | --- | --- | --- |
| Door 125 | Match Fields | Zone and finish | Data |

## Check your result

Each approved target field receives the reference value. Empty reference fields stay out of the preview.

## What to watch for

Avoid unique marks. Pinned and grouped targets are skipped.

---

[← All tools](README.md) · [Remap Values →](map-values.md)
