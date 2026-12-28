[All tools](README.md) · [Piping](README.md#piping) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/FixtureHosts.png) Unhosted Fixtures

Identify plumbing fixtures without a direct host element.

**GSI → Piping → Plumbing fixtures → Unhosted Fixtures**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use a host project containing plumbing fixtures.

## Steps

1. Run Unhosted Fixtures.
2. Check the placement type and level of each candidate family.
3. Click Save CSV to export the visible results.

## Example

| Level | Action | Host | Section |
| --- | --- | --- | --- |
| L3 | Unhosted Fixtures | None | Piping |

## Check your result

Only instances returning no direct host are listed.

## What to watch for

Free-standing fixtures may be intentional. A missing direct host does not prove a hosting error.

---

[← All tools](README.md) · [Sprinkler Assignments →](sprinkler-map.md)
