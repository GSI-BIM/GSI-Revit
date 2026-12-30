[All tools](README.md) · [MEP](README.md#mep) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.9/Guide.html)

# ![](icons/PipeRouteTransfer.png) Propagate Parameter

Copy a value from equipment or a fitting along selected connected pipe branches.

**GSI → MEP → Plumbing / Fire → Propagate Parameter**

Hold **Shift** and click the command to read these steps in Revit without starting it.

[Watch the short video](video/propagate-parameter.mp4) · Recorded with an earlier English interface.

## Before you start

Choose a source with pipe connectors and a populated parameter. The destination must accept the same kind of value.

## Steps

1. Select the source and choose **GSI → MEP → Plumbing / Fire → Propagate Parameter**. Alternatively, start the tool and finish picking the sources when prompted. Mark the outgoing pipe connections. Use **Select Matching Connections** only after checking the type and diameter.
2. Click **Choose Parameters** and pick the source and target. For example, copy the source Comments text into writable pipe Comments. Enable **Blanks only** to keep existing text.
3. Click **Preview Route**, compare **Before** and **After**, then **Apply**. Check skipped branches and source IDs. Cancel if the preview includes a branch that should stay unchanged.

## Example

| Source | Target | Preview Route | Downstream |
| --- | --- | --- | --- |
| Pump P-03 | Pipe Comments | Empty to P-03 | P-03 |

## Check your result

Verify the new value on a pipe downstream of the chosen outlet.

## What to watch for

For an empty preview, check connected outlets, compatible fields and the source value. Different source values feeding one branch may require separate reviews.

---

[← All tools](README.md) · [Create Schedule →](create-schedule.md)
