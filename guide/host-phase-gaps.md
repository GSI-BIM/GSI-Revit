[All tools](README.md) · [Coordination](README.md#coordination) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/HostPhaseGaps.png) Host Phase Check

Find family instances whose planned lifetime exceeds their host lifetime.

**GSI → Coordination → Phasing → Host Phase Check**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Check the phase sequence in the host project.

## Steps

1. Run Host Phase Check.
2. Review the reported host ID and mismatch.
3. Compare both objects on a phase-appropriate view.

## Example

| Host | Action | Issue | Section |
| --- | --- | --- | --- |
| 821 | Host Phase Check | Ends later | Coordination |

## Check your result

Each row flags an earlier start, later end or both.

## What to watch for

Direct hosts with known creation phases are checked. Linked hosts require manual review.

---

[← All tools](README.md) · [Phase Filter Usage →](phase-filter-use.md)
