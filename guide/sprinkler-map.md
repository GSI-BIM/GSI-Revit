[All tools](README.md) · [Piping](README.md#piping) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SprinklerMap.png) Sprinkler Assignments

Locate sprinklers by last-phase host MEP space and pipe system.

**GSI → Piping → Fire protection → Sprinkler Assignments**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use placed sprinkler families in the host model.

## Steps

1. Run Sprinkler Assignments.
2. Search by space number or filter for unassigned heads.
3. Select a row and click Show to inspect the reported item.

## Example

| Space | Action | System | Section |
| --- | --- | --- | --- |
| S314 | Sprinkler Assignments | FP-1 | Piping |

## Check your result

Each sprinkler lists the space and the system name supplied by the model.

## What to watch for

Check ceiling voids and family calculation points. A head may sit outside the space it serves.

---

[← All tools](README.md) · [Nearby Sprinklers →](head-proximity.md)
