[All tools](README.md) · [QA](README.md#qa) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PipeSlope.png) Pipe Slope

Find straight pipes whose absolute rise divided by horizontal run falls below a chosen percentage.

**GSI → QA → Systems → Pipe Slope**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Choose the minimum slope from your project requirements. This check covers all straight host pipes, including level pipes.

## Steps

1. Enter the minimum slope as a percentage.
2. Filter the results by system if required.
3. Choose a pipe and compare the two end elevations.

## Example

| Rise over 1 m | Action | Slope | Section |
| --- | --- | --- | --- |
| 5 mm | Pipe Slope | 0.5% | QA |

## Check your result

A 5 mm rise over a 1 m horizontal run gives 0.5%, below an example minimum of 1%.

## What to watch for

Vertical and unsupported runs are skipped. Reversing endpoints does not change the result. Confirm flow direction and system requirements separately.

---

[← All tools](README.md) · [Reassign Level →](reassign-level.md)
