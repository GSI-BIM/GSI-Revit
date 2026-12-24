[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.2.0-preview.2/Guide.html)

# ![](icons/PipeRoute.png) Propagate Parameter

Copy a value from equipment or a fitting along selected connected pipe branches.

**GSI → Mode → HVAC   /   Parameters → Propagate Parameter**

[Download the 0:21 video example](https://github.com/GSI-BIM/GSI-Revit/raw/v0.2.0-preview.2/guide/video/propagate-parameter.mp4) · English on-screen instructions, no audio.

## Before you start

Choose a source with pipe connectors and a populated parameter. The destination must accept the same kind of value.

## Steps

1. Select the source, then click **Propagate Parameter**. Alternatively, start the tool and finish picking the sources when prompted. Mark the outgoing pipe connections. Use **Select Matching Connections** only after checking the type and diameter.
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

[← Lesson index](README.md) · [Duct Wall Thickness →](duct-wall-thickness.md)
