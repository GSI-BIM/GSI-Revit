[All tools](README.md) · [Power](README.md#power) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RacewayKeys.png) Raceway Marks

Fill blank cable tray and conduit Mark values with a prefix and a sequence.

**GSI → Power → Containment → Raceway Marks**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a writable host model. Existing tray and conduit marks are reserved.

## Steps

1. Enter a prefix including the desired separator.
2. Review proposed marks in element ID order.
3. Choose the rows to number and apply the changes.

## Example

| Reserved | Action | New mark | Section |
| --- | --- | --- | --- |
| RW-001 | Raceway Marks | RW-002 | Power |

## Check your result

When RW-001 is reserved, the next blank item receives RW-002.

## What to watch for

Grouped items and read-only marks are skipped. Partial selection preserves the preview numbers and can leave gaps.

---

[← All tools](README.md) · [Beam Lengths →](beam-lengths.md)
