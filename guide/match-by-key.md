[All tools](README.md) · [Manage](README.md#manage) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/MatchByKey.png) Match by Key

Transfer text across two categories using a shared code instead of a spatial relationship.

**GSI → Manage → Parameters → Match by Key**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select source and target instances together. Include every relevant source to detect duplicate keys.

## Steps

1. Choose the source category and the destination category if prompted.
2. Choose a key and source value, then the matching target key and destination field.
3. Check source IDs, skipped counts and proposed changes. Apply the rows you accept.

## Example

| Source | Action | Target | Section |
| --- | --- | --- | --- |
| Panel P3, zone West | Match by Key | Fixture P3 receives West | Manage |

## Check your result

One selected source can supply multiple targets. Blank keys, ambiguous sources and missing data are skipped.

## What to watch for

Matching trims surrounding spaces and ignores case. Only the selection participates.

---

[← All tools](README.md) · [Field Bindings →](field-bindings.md)
