[All tools](README.md) · [Mechanical](README.md#mechanical) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/AirBalance.png) Net Airflow

Find the difference between supply air and total return plus exhaust in each space.

**GSI → Mechanical → Ventilation → Net Airflow**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Check the ventilation fields on the host MEP spaces before comparing flows.

## Steps

1. Run Net Airflow.
2. Inspect the three actual air rates and their signed balance.
3. Click Save CSV to export the visible results.

## Example

| Supply | Action | Net | Section |
| --- | --- | --- | --- |
| 500 m³/h | Net Airflow | 20 m³/h | Mechanical |

## Check your result

A zero balance means the three recorded values cancel out.

## What to watch for

This calculation omits infiltration and transfer paths. It does not establish room pressure.

---

[← All tools](README.md) · [Supply Shortfall →](supply-deficit.md)
