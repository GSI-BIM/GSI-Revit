[All tools](README.md) · [Piping](README.md#piping) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/DrainDirection.png) Drain Direction

Find sanitary pipes rising along the modelled flow direction.

**GSI → Piping → Hydraulics → Drain Direction**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use rigid sanitary pipes with directed inlet and outlet connectors.

## Steps

1. Run Drain Direction.
2. Review the rise and the inlet and outlet elevations.
3. Inspect flagged elements and verify system flow settings.

## Example

| Inlet | Action | Outlet | Section |
| --- | --- | --- | --- |
| 900 mm | Drain Direction | 930 mm | Piping |

## Check your result

An upward change over 1 mm appears in the report for nonvertical runs.

## What to watch for

The report excludes ambiguous flow direction. Verify pump discharges separately. This is a geometry check only.

---

[← All tools](README.md) · [Pipe Speed Limit →](pipe-velocity.md)
