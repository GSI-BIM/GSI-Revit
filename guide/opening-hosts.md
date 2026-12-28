[All tools](README.md) · [Envelope](README.md#envelope) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/OpeningHosts.png) Opening Hosts

Identify the element hosting each door and window.

**GSI → Envelope → Doors and windows → Opening Hosts**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. The report checks all relevant instances across phases, regardless of selection.

## Steps

1. Run Opening Hosts.
2. Filter by host ID or search for No direct host.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Mark | Action | Host | Section |
| --- | --- | --- | --- |
| W17 | Opening Hosts | 590 | Envelope |

## Check your result

Each instance points to its host and host type when available.

## What to watch for

Nested or face-based families can have a different host arrangement.

---

[← All tools](README.md) · [Narrow Doors →](narrow-doors.md)
