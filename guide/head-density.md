[All tools](README.md) · [Piping](README.md#piping) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/HeadDensity.png) Area per Sprinkler

Summarise space area and modelled sprinkler count by host MEP space.

**GSI → Piping → Fire protection → Area per Sprinkler**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use placed sprinkler families in the host model.

## Steps

1. Run Area per Sprinkler.
2. Compare the area divided by the head count across listed spaces.
3. Click Save CSV to export the visible results.

## Example

| Area | Action | Heads | Section |
| --- | --- | --- | --- |
| 48 m² | Area per Sprinkler | 4 | Piping |

## Check your result

Each last-phase space with assigned heads has one area and count row.

## What to watch for

This is an inventory ratio only. It excludes unassigned heads and spaces without heads and cannot assess coverage or compliance.

---

[← All tools](README.md) · [Mixed Sprinkler Types →](head-types.md)
