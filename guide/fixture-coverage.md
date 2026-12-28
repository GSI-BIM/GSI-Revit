[All tools](README.md) · [Piping](README.md#piping) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/FixtureCoverage.png) Fixture Coverage

Find host rooms with no matching plumbing fixtures, including rooms with no devices.

**GSI → Piping → Plumbing fixtures → Fixture Coverage**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use enclosed rooms in the last host phase.

## Steps

1. Run Fixture Coverage.
2. Enter a room name fragment and an optional family or type fragment. Leave either blank to include all.
3. Review zero counts first and inspect the matching types.

## Example

| Rooms | Action | Type | Section |
| --- | --- | --- | --- |
| Restroom | Fixture Coverage | Basin | Piping |

## Check your result

Every matching room has a count, a breakdown of matching fixtures and its total number of fixtures.

## What to watch for

Only host room associations are counted. Fixture names depend on the project library.

---

[← All tools](README.md) · [Device Marks →](room-device-marks.md)
