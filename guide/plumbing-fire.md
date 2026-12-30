[All tools](README.md) · [Getting started](README.md#getting-started) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.9/Guide.html)

# ![](icons/RibbonModePlumbing.png) Plumbing and fire protection in the MEP section

Check water, waste and fire protection systems across the host model.

Choose **GSI → Start → User Guide** to read this topic in Revit.

[Watch the short video](video/plumbing-fire.mp4) · Recorded with an earlier English interface.

## Before you start

Use a test copy with pipes assigned to classified Revit systems.

## Steps

1. Open **GSI → MEP** and find **Plumbing / Fire**. This panel has its own **System Name**, **Sum Parameters**, **Sort Order** and **Quantity** controls.
2. Click **Sum Parameters** in this panel. GSI identifies eligible systems by their Revit classifications. The current selection does not limit this summary.
3. Check the reported categories and pipe lengths. Compare them with a pipe schedule that includes the same systems. For a plumbing schedule, use **Create Schedule** in the same panel.

## Example

| Section | Panel | Scope | Compare |
| --- | --- | --- | --- |
| MEP | Plumbing / Fire | Host model | Pipe schedule |

## Check your result

The report includes supported pipes outside the selection.

## What to watch for

If a system is missing, check its classification and connections. For a selection-only total, use **Sum Parameters** on the **HVAC** panel and choose **Entire selection**.

---

[← All tools](README.md) · [Quantity →](quantity.md)
