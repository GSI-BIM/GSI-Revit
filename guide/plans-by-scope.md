[All tools](README.md) · [Views](README.md#views) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PlansByScope.png) Plans by Scope

Create missing dependent floor plans for a set of scope boxes.

**GSI → Views → Create → Plans by Scope**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Prepare scope boxes and floor plans that allow dependent views.

## Steps

1. Select the primary floor plans.
2. Select the boxes to cover on each floor.
3. Check the proposed names and apply selected pairs.

## Example

| Primary | Action | Dependent | Section |
| --- | --- | --- | --- |
| Level 2 | Plans by Scope | Level 2 - West | Views |

## Check your result

Each new dependent uses its selected scope box.

## What to watch for

Existing assignments and occupied names are skipped. A blocked scope parameter cancels the batch.

---

[← All tools](README.md) · [Plan Name Pattern →](name-by-level.md)
