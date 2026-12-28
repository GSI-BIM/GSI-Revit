[All tools](README.md) · [Envelope](README.md#envelope) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RoofGlazing.png) Roof Windows

Identify window families hosted directly by roofs.

**GSI → Envelope → Roofs → Roof Windows**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. The report checks all relevant instances across phases, regardless of selection.

## Steps

1. Run Roof Windows.
2. Review the roof type and host ID beside each opening.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Window | Action | Roof | Section |
| --- | --- | --- | --- |
| SK2 | Roof Windows | 713 | Envelope |

## Check your result

Each directly roof-hosted window is listed.

## What to watch for

Skylights modelled in other categories are excluded.

---

[← All tools](README.md) · [Door Handing →](swing-audit.md)
