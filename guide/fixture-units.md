[All tools](README.md) · [Piping](README.md#piping) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/FixtureUnits.png) Fixture Unit Loads

Review fixture unit fields recorded on pipe runs for cold, hot and waste services.

**GSI → Piping → Plumbing fixtures → Fixture Unit Loads**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Check the calculation settings for the host piping systems.

## Steps

1. Run Fixture Unit Loads.
2. Inspect the available unit fields against the system name.
3. Click Save CSV to export the visible results.

## Example

| Cold | Action | Hot | Section |
| --- | --- | --- | --- |
| 6 FU | Fixture Unit Loads | 3 FU | Piping |

## Check your result

Each pipe with a usable fixture unit reading lists the individual fields without adding them together.

## What to watch for

Values are carried by pipe runs and may repeat along a route. Do not sum downstream and upstream values.

---

[← All tools](README.md) · [Fixture Mix by Room →](fixture-counts.md)
