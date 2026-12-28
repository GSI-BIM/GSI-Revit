[All tools](README.md) · [Mechanical](README.md#mechanical) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SpaceAirCheck.png) Air Budget

Compare space design flows with assigned terminal totals for supply, return and exhaust.

**GSI → Mechanical → Ventilation → Air Budget**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Place MEP spaces and assign design rates in the last host phase.

## Steps

1. Run Air Budget.
2. Check each service for missing terminals, missing values and signed differences.
3. Inspect the affected spaces or export the report.

## Example

| Supply | Action | Terminals | Section |
| --- | --- | --- | --- |
| 450 m³/h | Air Budget | 400 m³/h | Mechanical |

## Check your result

Each enclosed space appears even if no terminal is assigned. Values are in m³/h.

## What to watch for

Only unambiguous HVAC connector classifications contribute. Missing data makes totals incomplete. No balancing is performed.

---

[← All tools](README.md) · [Net Airflow →](air-balance.md)
