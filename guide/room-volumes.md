[All tools](README.md) · [Space](README.md#space) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RoomVolumes.png) Room Volumes

Sum computed room volumes and locate unavailable values.

**GSI → Space → Room limits → Room Volumes**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a host project with enclosed rooms. Choose a phase when prompted.

## Steps

1. Run Room Volumes.
2. Check the phase and review missing calculations.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Phase | Action | Volume | Section |
| --- | --- | --- | --- |
| New | Room Volumes | 144 m³ | Space |

## Check your result

Positive model volumes are totalled and missing values are flagged.

## What to watch for

Enable volume calculations in Revit if needed. GSI does not change that setting.

---

[← All tools](README.md) · [Room Heights →](room-heights.md)
