[All tools](README.md) · [Piping](README.md#piping) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/FixtureRooms.png) Fixture Assignments

Review plumbing fixtures against architectural rooms and instance marks.

**GSI → Piping → Plumbing fixtures → Fixture Assignments**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use a host project containing plumbing fixtures.

## Steps

1. Run Fixture Assignments.
2. Filter by room number or look for missing room assignments.
3. Click Save CSV to export the visible results.

## Example

| Fixture | Action | Room | Section |
| --- | --- | --- | --- |
| WC-1 | Fixture Assignments | 104 | Piping |

## Check your result

Each fixture lists its last-phase host room and mark.

## What to watch for

The host model must contain the rooms. Verify phase and room calculation points for boundary fixtures.

---

[← All tools](README.md) · [Fixture Mounting Heights →](fixture-heights.md)
