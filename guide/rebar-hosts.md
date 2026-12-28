[All tools](README.md) · [Structure](README.md#structure) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RebarHosts.png) Rebar Hosts

Find the host elements for standard reinforcing bar sets or list the sets on each host.

**GSI → Structure → Reinforcement → Rebar Hosts**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select standard Rebar or clear the selection to scan the host project.

## Steps

1. Choose reinforcement sets or host elements when both are available.
2. Read the related element IDs.
3. Show a host or export the set list.

## Example

| Host ID | Action | Set IDs | Section |
| --- | --- | --- | --- |
| 412 | Rebar Hosts | 67, 68 | Structure |

## Check your result

The host report gives one row per resolved element with its related set IDs.

## What to watch for

Unresolved hosts are counted in the summary. The report excludes linked files, fabric sheets and system bars.

---

[← All tools](README.md) · [Bar Lengths →](rebar-lengths.md)
