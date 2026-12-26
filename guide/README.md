# GSI for Revit · User guide

For help in Revit, hover over a button for the short version or hold **Shift** while clicking a command to open its instructions. Choose **GSI Model → Start → User Guide** to search all 89 entries. The 81 tools are grouped by ribbon tab.

[Download the offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.3.0-preview.1/Guide.html) · [25 shared parameters and file formats](reference.md)

## First exercise

Start with a copy of a project. Open [Account](account.md) to register, open [GSI Model](general.md) and try [Line Length](line-length.md). The guide works offline. GSI checks access online when starting a tool.

## First mechanical schedule

Choose [HVAC](hvac.md). Run [System Name](system-name.md), [Sort Order](sort-order.md) and [Quantity](quantity.md). [Fill descriptions](populate-schedule-fields.md), open [GSI Data](schedules-qa.md), then [Create Schedule](create-schedule.md).

## Getting started

| Button | Goal |
| --- | --- |
| [The six GSI tabs](mode.md) | Find a tool by the task you want to complete. |
| [GSI Model](general.md) | Manage links, select related elements and measure lines. |
| [GSI MEP for HVAC](hvac.md) | Check selected lengths, prepare duct descriptions and number mechanical equipment. |
| [Plumbing / Fire on GSI MEP](plumbing-fire.md) | Check water, waste and fire protection systems across the host model. |
| [Drawings and checks](schedules-qa.md) | Find schedules, check the drawing set and trace an issue back to its model element. |

## GSI Model

| Button | Goal |
| --- | --- |
| [Account](account.md) | Register once, check your connection or remove a registration. |
| [User Guide](user-guide.md) | Keep a tool’s instructions beside your model while you work. |
| [Load Links](load-links.md) | Place local or Revit Server models by shared coordinates and control their worksets. |
| [Linked Element ID](linked-element-id.md) | Copy the ID of an element inside a loaded Revit link. |
| [Export Models](export-models.md) | Export RVT copies or Navisworks files from a model list. |
| [Selection Shelf](selection-shelf.md) | Save a named selection and recall it in another view of the same open project. |
| [Match Types](select-type.md) | Select all instances of one or more sample types in the view or host project. |
| [Invert Model Selection](invert-view.md) | Replace the selection with the other model items in the active view. |
| [Find by Parameter](parameter-search.md) | Search instance parameter values in the selection or the active view. |
| [Select Workset](workset-picker.md) | Select the loaded model items assigned to a user workset. |
| [Hidden Elements](view-hidden.md) | List elements hidden individually in the active view. |
| [Room Contents](room-contents.md) | List family instances assigned to architectural rooms in the host project. |
| [Trace Connections](trace-network.md) | Follow a physical MEP route across fittings and branches to its equipment boundaries. |
| [Family Hierarchy](family-tree.md) | Find a parent family, its shared nested components and their nesting depth. |
| [Find Hosts](find-hosts.md) | Locate the hosts of selected families, openings and insulation. |
| [Line Length](line-length.md) | Add up the lengths of selected detail or model curves. GSI copies the total in metres. |

## GSI MEP

| Button | Goal |
| --- | --- |
| [System Name](system-name.md) | Normalise system names for grouping in a schedule. |
| [Sum Parameters](sum-parameters.md) | Read numeric totals without writing values to elements. |
| [Sort Order](sort-order.md) | Write a numeric key that orders elements within schedule groups. |
| [Quantity](quantity.md) | Choose whether to recalculate quantities or preserve existing entries. |
| [Quantity → Overwrite](overwrite.md) | Recalculate both GSI_Quantity and GSI_Unit with category allowances. |
| [Quantity → Fill Blanks](fill-blanks.md) | Complete missing quantities and units independently. |
| [Duct Wall Thickness](duct-wall-thickness.md) | Calculate GSI_DuctWallThickness for rigid ducts and fittings. |
| [Thickness Issues in 3D](thickness-issues.md) | Locate elements skipped during the latest duct wall thickness calculation. |
| [Duct Descriptions](duct-descriptions.md) | Build GSI_Description from duct type comments, leakage class, thickness and size. |
| [Unions at Levels](unions-at-levels.md) | Split vertical rectangular ducts at levels and insert compatible unions. |
| [Populate Schedule Fields](populate-schedule-fields.md) | Map ventilation and heating family data into the GSI schedule fields. |
| [Number Fire Dampers](number-fire-dampers.md) | Classify damper types and assign numbers to their instances. |
| [Number Air Terminals](number-air-terminals.md) | Assign terminal identifiers in a continuous or system-based series. |
| [Propagate Parameter](propagate-parameter.md) | Copy a value from equipment or a fitting along selected connected pipe branches. |
| [Create Schedule](create-schedule.md) | Create a nine-column GSI schedule grouped by system and ordered by the sort key. |

## GSI Data

| Button | Goal |
| --- | --- |
| [Create Schedule](create-schedule.md) | Create a nine-column GSI schedule grouped by system and ordered by the sort key. |
| [Write Element IDs](write-element-ids.md) | Store the current Revit element ID as searchable text in GSI_ElementId. |
| [Write Floor](write-floor.md) | Label an element’s floor from the lowest point of its geometry. |
| [Write Room](write-room.md) | Write room information from an architectural link to point-based host elements. |
| [Fill Parameters](fill-parameters.md) | Use rules to write up to six existing instance or type parameters. |
| [Copy Field](copy-field.md) | Write the displayed value of one instance field into a text field. |
| [Join Fields](join-fields.md) | Combine two instance fields into a single label. |
| [Extract Text](split-field.md) | Take the part of a value before or after a delimiter. |
| [Find and Replace](replace-text.md) | Replace literal text in a selected instance field. |
| [Clean Text](clean-text.md) | Trim spaces or standardise the case of instance text. |
| [Number by Position](spatial-number.md) | Number a selection in model coordinate order or by element ID. |
| [Compare Fields](compare-fields.md) | Find conflicting values or missing fields on selected instances. |
| [Count by Value](value-counts.md) | Group selected items by a parameter and inspect each group. |
| [Export Text](export-text.md) | Export one writable instance field for editing in a spreadsheet. |
| [Import Text](import-text.md) | Review and apply edits from the matching Export Text table. |
| [Schedule Builder](schedule-builder.md) | Make a custom schedule with your own field selection and column order. |
| [Import Excel](import-excel.md) | Copy a worksheet or range into an editable Revit schedule header. |

## GSI Views

| Button | Goal |
| --- | --- |
| [Duplicate Views](duplicate-views.md) | Copy several views at once, with optional detailing or a link to the primary view. |
| [Plans by Level](plans-by-level.md) | Create floor, ceiling or structural plans for a set of levels. |
| [Rename Views](rename-views.md) | Apply a prefix, suffix or literal replacement to selected view names. |
| [Assign View Template](assign-template.md) | Link multiple compatible views to a shared template. |
| [Match View Filters](match-filters.md) | Bring filters from the active view into other views with their graphics, visibility and enabled state. |
| [Set View Scale](set-view-scale.md) | Rescale several independent drawing views together. |
| [Match Plan Crop](match-crop.md) | Apply the active plan’s rectangular crop across parallel plans. |
| [Focus in 3D](focus-in3-d.md) | Create a new isometric view with a section box around selected model elements. |
| [Unplaced Views](unplaced-views.md) | List printable graphical views that have no viewport on any sheet. |
| [Template Usage](template-usage.md) | Count direct view assignments for every template and show sample view names. |

## GSI Sheets

| Button | Goal |
| --- | --- |
| [Renumber Sheets](renumber-sheets.md) | Change sheet numbers as a sequence with a shared prefix and suffix. |
| [Create Sheets](new-sheets.md) | Create a sequence of blank sheets with one title block type and a shared name. |
| [Sheets from Views](sheets-from-views.md) | Place one unplaced drawing on each new sheet, ordered by view name. |
| [Convert Placeholders](build-placeholders.md) | Turn reserved sheet entries into real drawing sheets with title blocks. |
| [Repeat Legend](repeat-legends.md) | Place the same legend on matching sheets using its position relative to the title block. |
| [Align Viewport Centres](align-viewports.md) | Move a viewport on each matching sheet to the same centre relative to its title block. |
| [Repeat Schedule](repeat-schedules.md) | Place a schedule on additional sheets at a matching insertion point. |
| [Change Title Blocks](swap-title-blocks.md) | Replace one title block per sheet on a batch of drawings. |
| [Include Revision](include-revision.md) | Include an unissued revision on several sheets while keeping existing revisions. |
| [Sheet Audit](sheet-audit.md) | Flag missing or extra title blocks, empty layouts and viewport boxes outside sheet bounds. |
| [Sheet Contents](sheet-index.md) | List each drawing sheet with its placed views, scales and schedules. |

## GSI QA

| Button | Goal |
| --- | --- |
| [Clash Manager](clash-manager.md) | Locate reported clashes in 3D and track review decisions. |
| [Find by ID](find-by-id.md) | Find one or more elements in the active project using their numeric Revit IDs. |
| [Open Ends](open-ends.md) | Find unconnected end connectors on rigid and flexible ducts and pipes. |
| [Check GSI Fields](check-gsi-fields.md) | Check selected GSI fields on mechanical and plumbing elements. |
| [Review Warnings](warning-review.md) | Group existing Revit warnings and locate affected or related elements. |
| [CAD Inventory](cad-inventory.md) | Compare imported and linked CAD instances and check their placement and pinning. |
| [Repeated Marks](duplicate-marks.md) | Find repeated nonempty Mark values within each model category. |
| [Coincident Items](coincident-items.md) | Flag same-type family insertion points and rigid MEP endpoints that coincide within 1 mm. |
| [Dimension Overrides](dimension-overrides.md) | Find dimension values replaced with custom text, including edits in individual segments. |
| [Room and Space Issues](spatial-issues.md) | Find unplaced and zero-area rooms and MEP spaces throughout the host project. |
| [Short MEP Runs](short-segments.md) | Find rigid duct, pipe, conduit and cable tray segments below a length you specify. |
| [Unassigned Runs](missing-systems.md) | Find rigid and flexible pipes or ducts without a Revit system object. |
| [Duct Velocity](duct-velocity.md) | Check the air speeds already recorded by Revit against a project limit. |
| [Pipe Slope](pipe-slope.md) | Find straight pipes whose absolute rise divided by horizontal run falls below a chosen percentage. |
| [Reassign Level](reassign-level.md) | Change the reference level of rigid ducts, pipes and cable trays using their bottom elevation. |
| [Insulation Area](insulation-area.md) | Calculate external insulation area for rigid ducts and fittings and write it to a chosen field. |
