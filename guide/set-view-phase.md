[All tools](README.md) · [View Control](README.md#view-control) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SetViewPhase.png) Set View Phase

Change the construction phase of several independent views without changing their phase filter.

**GSI → View Control → View sets → Set View Phase**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Confirm the target phase in the host project.

## Steps

1. Choose a project phase.
2. Review each current and proposed phase.
3. Select the required views and apply.

## Example

| Before | Action | After | Section |
| --- | --- | --- | --- |
| Existing | Set View Phase | New | View Control |

## Check your result

The selected views use the target phase. Element creation and demolition phases are unchanged.

## What to watch for

Changing the view phase may hide or reveal elements. Template controls and primary and dependent groups are respected.

---

[← All tools](README.md) · [Parameter Usage →](schedule-usage.md)
