[All tools](README.md) · [Structure](README.md#structure) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/FootingHosts.png) Foundation Hosts

Identify host walls and other parent elements of structural foundations.

**GSI → Structure → Foundations → Foundation Hosts**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select foundations or clear the selection to scan the host project.

## Steps

1. Choose foundation rows or host rows if hosts were found.
2. Inspect the parent IDs or lists of related foundations.
3. Select a row and click Show.

## Example

| Wall ID | Action | Footings | Section |
| --- | --- | --- | --- |
| 207 | Foundation Hosts | 2 | Structure |

## Check your result

The reverse report lists each resolved host once, even when it has several foundation instances.

## What to watch for

Unhosted foundations can be intentional. The lookup uses stable element references within the current document.

---

[← All tools](README.md) · [Overlapping Bounds →](footing-overlap.md)
