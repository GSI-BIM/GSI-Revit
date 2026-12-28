[All tools](README.md) · [Manage](README.md#manage) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SwapSymbols.png) Change Family Type

Switch selected family instances to another type in the same family.

**GSI → Manage → Families → Change Family Type**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select unpinned instances outside groups.

## Steps

1. Choose one family in the selection.
2. Pick the replacement type.
3. Review eligible rows and apply selected changes.

## Example

| Current | Action | New | Section |
| --- | --- | --- | --- |
| Single 800 | Change Family Type | Single 900 | Manage |

## Check your result

The chosen instances use the replacement type.

## What to watch for

Check dimensions, hosts and MEP connections. Nested instances are skipped.

---

[← All tools](README.md) · [Workset Loads →](workset-loads.md)
