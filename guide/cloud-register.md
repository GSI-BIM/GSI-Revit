[All tools](README.md) · [Issue](README.md#issue) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/CloudRegister.png) Cloud Register

Trace revision clouds to their owner views and potential host sheets.

**GSI → Issue → Revisions → Cloud Register**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the project where the revision clouds were drawn.

## Steps

1. Run Cloud Register.
2. Search for a revision description, view name or sheet number.
3. Select a row and click Show to inspect a cloud.

## Example

| Owner | Action | Sheet | Section |
| --- | --- | --- | --- |
| Plan L1 | Cloud Register | A101 | Issue |

## Check your result

Each cloud has its own row, even when its view has no sheet.

## What to watch for

Sheet references indicate possible placements. Visibility and annotation crops can hide a cloud. Legend clouds do not contribute to sheet revisions.

---

[← All tools](README.md) · [Missing Revision →](revision-gaps.md)
