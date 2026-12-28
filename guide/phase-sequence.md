[All tools](README.md) · [Coordination](README.md#coordination) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PhaseSequence.png) Phase Order

Audit missing phase references and demolition before creation.

**GSI → Coordination → Phasing → Phase Order**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Check the phase sequence in the host project.

## Steps

1. Run Phase Order.
2. Read the reported phase problem and object ID.
3. Inspect the object phase properties in the model.

## Example

| Created | Action | Removed | Section |
| --- | --- | --- | --- |
| Phase 2 | Phase Order | Phase 1 | Coordination |

## Check your result

Missing creation, unresolved references or reversed spans are flagged.

## What to watch for

A temporary object with identical creation and demolition phases is valid.

---

[← All tools](README.md) · [Host Phase Check →](host-phase-gaps.md)
