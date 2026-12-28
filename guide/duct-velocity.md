[All tools](README.md) · [QA](README.md#qa) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/DuctVelocity.png) Duct Velocity

Check the air speeds already recorded by Revit against a project limit.

**GSI → QA → Systems → Duct Velocity**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Verify that Revit has current duct calculations. Get the intended velocity limit from your project specification.

## Steps

1. Enter the maximum speed in metres per second.
2. Check the count of missing and zero values.
3. Inspect ducts above the limit and review their systems.

## Example

| Example limit | Action | Above limit | Section |
| --- | --- | --- | --- |
| 5 m/s | Duct Velocity | 6 m/s | QA |

## Check your result

With an example limit of 5 m/s, a duct at 6 m/s is listed and one at 5 m/s is excluded.

## What to watch for

Only stored rigid-duct velocities are read. A zero or missing result may indicate incomplete calculations. This check does not size ductwork or verify compliance.

---

[← All tools](README.md) · [Pipe Slope →](pipe-slope.md)
