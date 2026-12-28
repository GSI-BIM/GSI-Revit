[All tools](README.md) · [QA](README.md#qa) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/ShortSegments.png) Short MEP Runs

Find rigid duct, pipe, conduit and cable tray segments below a length you specify.

**GSI → QA → Systems → Short MEP Runs**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Decide which centreline length warrants a check. The starting value is only an example.

## Steps

1. Enter a minimum length in millimetres.
2. Click Continue and review the measured lengths.
3. Choose a short segment and click Show.

## Example

| Minimum | Action | Flagged | Section |
| --- | --- | --- | --- |
| 100 mm | Short MEP Runs | 72 mm | QA |

## Check your result

With a 100 mm minimum, a 72 mm pipe is listed and a 100 mm pipe is excluded.

## What to watch for

The calculation uses the length of each individual run in the host project. Fittings and flexible runs are outside this check.

---

[← All tools](README.md) · [Unassigned Runs →](missing-systems.md)
