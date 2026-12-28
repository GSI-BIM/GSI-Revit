[All tools](README.md) · [Model](README.md#model) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/FindHosts.png) Find Hosts

Locate the hosts of selected families, openings and insulation.

**GSI → Model → Relationships → Find Hosts**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select one or more hosted items in the current project.

## Steps

1. Run Find Hosts.
2. Read the child IDs beside each host.
3. Choose a host and click Show.

## Example

| Selected | Action | Host | Section |
| --- | --- | --- | --- |
| 2 windows | Find Hosts | 1 wall | Model |

## Check your result

Two windows in one wall produce one wall row with both window IDs.

## What to watch for

A host in a linked file can appear as the link instance. The report lists up to twelve child IDs per host and a count for the rest.

---

[← All tools](README.md) · [Line Length →](line-length.md)
