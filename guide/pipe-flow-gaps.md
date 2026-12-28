[All tools](README.md) · [Piping](README.md#piping) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PipeFlowGaps.png) Idle Pipes

Locate rigid pipes with unavailable or effectively zero flow values.

**GSI → Piping → Hydraulics → Idle Pipes**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Check the calculation settings for the host piping systems.

## Steps

1. Run Idle Pipes.
2. Group the results by system text and inspect the reported state.
3. Select a row and click Show to inspect the reported item.

## Example

| Pipe | Action | Flow | Section |
| --- | --- | --- | --- |
| CHW-2 | Idle Pipes | Zero | Piping |

## Check your result

Runs with a nonzero flow magnitude are omitted.

## What to watch for

Inactive branches and intentionally isolated runs may appear. Check calculation modes and connectivity separately.

---

[← All tools](README.md) · [Reynolds Ranking →](pipe-reynolds.md)
