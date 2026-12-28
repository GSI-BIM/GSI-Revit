[All tools](README.md) · [Systems](README.md#systems) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PortGaps.png) Port Gaps

Find free ends near each other that may need a connection.

**GSI → Systems → Ports → Port Gaps**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select both sides of suspected gaps, including any fittings to check.

## Steps

1. Enter the largest gap to list in millimetres.
2. Compare the two port sizes and the measured gap.
3. Use the two owner IDs to inspect the pair in Revit.

## Example

| Search limit | Action | Found gap | Section |
| --- | --- | --- | --- |
| 25 mm | Port Gaps | 12 mm | Systems |

## Check your result

With a 25 mm limit, two free ends 12 mm apart in the same domain appear together.

## What to watch for

Proximity alone cannot confirm orientation or compatibility. Only end ports on distinct selected owners are paired. If more than 10,000 pairs match, reduce the gap limit or narrow the selection.

---

[← All tools](README.md) · [Port Mismatches →](port-mismatch.md)
