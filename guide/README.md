# GSI for Revit · User guide

For help in Revit, hover over a button for the short version or hold **Shift** while clicking a command to open its instructions. Choose **GSI → User Guide** to search all 39 entries. Menu headings, mode choices and tools each have a page.

[Download the offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.2.0-preview.4/Guide.html) · [25 shared parameters and file formats](reference.md)

## First exercise

Start with a copy of a project. Open [Account](account.md) to register, choose [General](general.md) from [Mode](mode.md) and try [Line Length](line-length.md). The guide works offline. GSI checks access online when starting a tool.

## First mechanical schedule

Choose [HVAC](hvac.md). Run [System Name](system-name.md), [Sort Order](sort-order.md) and [Quantity](quantity.md). [Fill descriptions](populate-schedule-fields.md), switch to [Schedules + QA](schedules-qa.md), then [Create Schedule](create-schedule.md).

## Getting started

| Button | Goal |
| --- | --- |
| [Mode](mode.md) | Use the Mode menu to change which tools appear on the GSI tab. |
| [Account](account.md) | Register for free, check access or remove your registration. |
| [User Guide](user-guide.md) | Keep a tool’s instructions beside your model while you work. |
| [Mode → General](general.md) | Show the model coordination, parameter and measurement tools. |
| [Mode → HVAC](hvac.md) | Show tools for ventilation, heating, ductwork and numbering. |
| [Mode → Plumbing / Fire](plumbing-fire.md) | Work with water, waste and fire protection systems across the host model. |
| [Mode → Schedules + QA](schedules-qa.md) | Show schedule, sheet and model review tools. |

## General

| Button | Goal |
| --- | --- |
| [Load Links](load-links.md) | Place local or Revit Server models by shared coordinates and control their worksets. |
| [Linked Element ID](linked-element-id.md) | Copy the ID of an element inside a loaded Revit link. |
| [Export Models](export-models.md) | Export RVT copies or Navisworks files from a model list. |
| [Write Element IDs](write-element-ids.md) | Store the current Revit element ID as searchable text in GSI_ElementId. |
| [Write Floor](write-floor.md) | Label an element’s floor from the lowest point of its geometry. |
| [Write Room](write-room.md) | Write room information from an architectural link to point-based host elements. |
| [Line Length](line-length.md) | Add up the lengths of selected detail or model curves. GSI copies the total in metres. |
| [Fill Parameters](fill-parameters.md) | Use rules to write up to six existing instance or type parameters. |
| [Clash Manager](clash-manager.md) | Locate reported clashes in 3D and track review decisions. |

## HVAC

| Button | Goal |
| --- | --- |
| [System Name](system-name.md) | Normalise system names for grouping in a schedule. |
| [Sum Parameters](sum-parameters.md) | Read numeric totals without writing values to elements. |
| [Sort Order](sort-order.md) | Write a numeric key that orders elements within schedule groups. |
| [Quantity](quantity.md) | Choose whether to recalculate quantities or preserve existing entries. |
| [Quantity → Overwrite](overwrite.md) | Recalculate both GSI_Quantity and GSI_Unit with category allowances. |
| [Quantity → Fill Blanks](fill-blanks.md) | Complete missing quantities and units independently. |
| [Propagate Parameter](propagate-parameter.md) | Copy a value from equipment or a fitting along selected connected pipe branches. |
| [Duct Wall Thickness](duct-wall-thickness.md) | Calculate GSI_DuctWallThickness for rigid ducts and fittings. |
| [Thickness Issues in 3D](thickness-issues.md) | Locate elements skipped during the latest duct wall thickness calculation. |
| [Duct Descriptions](duct-descriptions.md) | Build GSI_Description from duct type comments, leakage class, thickness and size. |
| [Unions at Levels](unions-at-levels.md) | Split vertical rectangular ducts at levels and insert compatible unions. |
| [Populate Schedule Fields](populate-schedule-fields.md) | Map ventilation and heating family data into the GSI schedule fields. |
| [Number Fire Dampers](number-fire-dampers.md) | Classify damper types and assign numbers to their instances. |
| [Number Air Terminals](number-air-terminals.md) | Assign terminal identifiers in a continuous or system-based series. |

## Plumbing / Fire

| Button | Goal |
| --- | --- |
| [System Name](system-name.md) | Normalise system names for grouping in a schedule. |
| [Sum Parameters](sum-parameters.md) | Read numeric totals without writing values to elements. |
| [Sort Order](sort-order.md) | Write a numeric key that orders elements within schedule groups. |
| [Quantity](quantity.md) | Choose whether to recalculate quantities or preserve existing entries. |
| [Quantity → Overwrite](overwrite.md) | Recalculate both GSI_Quantity and GSI_Unit with category allowances. |
| [Quantity → Fill Blanks](fill-blanks.md) | Complete missing quantities and units independently. |
| [Create Schedule](create-schedule.md) | Create a nine-column GSI schedule grouped by system and ordered by the sort key. |

## Schedules + QA

| Button | Goal |
| --- | --- |
| [Create Schedule](create-schedule.md) | Create a nine-column GSI schedule grouped by system and ordered by the sort key. |
| [Schedule Builder](schedule-builder.md) | Make a custom schedule with your own field selection and column order. |
| [Import Excel](import-excel.md) | Copy a worksheet or range into an editable Revit schedule header. |
| [Renumber Sheets](renumber-sheets.md) | Change sheet numbers as a sequence with a shared prefix and suffix. |
| [Find by ID](find-by-id.md) | Find one or more elements in the active project using their numeric Revit IDs. |
| [Open Ends](open-ends.md) | Find unconnected end connectors on rigid and flexible ducts and pipes. |
| [Check GSI Fields](check-gsi-fields.md) | Check selected GSI fields on mechanical and plumbing elements. |
| [Reassign Level](reassign-level.md) | Change the reference level of rigid ducts, pipes and cable trays using their bottom elevation. |
| [Insulation Area](insulation-area.md) | Calculate external insulation area for rigid ducts and fittings and write it to a chosen field. |
