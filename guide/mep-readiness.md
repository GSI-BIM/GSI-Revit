[All tools](README.md) · [QA](README.md#qa) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/MepReadiness.png) MEP Preflight

Find incomplete runs, fittings and accessories before a model handover.

**GSI → QA → Engineering → MEP Preflight**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use the host piping and ductwork model.

## Steps

1. Run MEP Preflight.
2. Search by reason or combine several search terms.
3. Select an item and click Show to review its connections.

## Example

| Element | Action | Reason | Section |
| --- | --- | --- | --- |
| Duct | MEP Preflight | Open end | QA |

## Check your result

Each flagged item has one row with every detected reason.

## What to watch for

Open ends may be intentional. Checks use model data and do not establish compliance.

---

[← All tools](README.md) · [Room Areas →](room-area-book.md)
