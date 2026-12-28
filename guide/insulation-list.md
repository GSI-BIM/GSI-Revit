[All tools](README.md) · [Systems](README.md#systems) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/InsulationList.png) Insulation List

Check the external insulation type and thickness on selected hosts.

**GSI → Systems → Insulation → Insulation List**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select rigid pipes or ducts, including runs with different insulation types.

## Steps

1. Run Insulation List.
2. Search by type, thickness or system name.
3. Review layer IDs and use the rows to select their hosts.

## Example

| Layer | Action | Row selects | Section |
| --- | --- | --- | --- |
| 25 mm | Insulation List | Host pipe | Systems |

## Check your result

A pipe with a 25 mm layer appears with the type name and layer ID.

## What to watch for

The report shows one row per external layer. Bare runs are counted in the heading. Internal duct lining is reviewed separately.

---

[← All tools](README.md) · [Add Insulation →](add-jacket.md)
