[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.0-preview.1/Guide.html)

# ![](icons/PortGaps.png) Port Gaps

Find free ends near each other that may need a connection.

**GSI Systems → Ports → Port Gaps**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select both sides of suspected gaps, including any fittings to check.

## Steps

1. Enter the largest gap to list in millimetres.
2. Compare the two port sizes and the measured gap.
3. Use the two owner IDs to inspect the pair in Revit.

## Example

| Search limit | Action | Found gap | Group |
| --- | --- | --- | --- |
| 25 mm | Port Gaps | 12 mm | Networks |

## Check your result

With a 25 mm limit, two free ends 12 mm apart in the same domain appear together.

## What to watch for

Proximity alone cannot confirm orientation or compatibility. Only end ports on distinct selected owners are paired. Use at most 3,000 free ends and 10,000 pairs.

---

[← Lesson index](README.md) · [Port Mismatches →](port-mismatch.md)
