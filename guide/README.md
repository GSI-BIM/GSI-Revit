# GSI for Revit · User guide and command reference

**Preview 0.4.9** · Revit 2021–2026 on Windows · 494 free tools

[Download the Windows installer](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.9/GSI-Revit-Setup.exe) · [Release notes](https://github.com/GSI-BIM/GSI-Revit/releases/tag/v0.4.9) · [Verify the download](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.9/SHA256SUMS.txt) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.9/Guide.html)

## Getting started

**Updating from 0.4.8?** Open **GSI → Start → Updates**, choose **Download update** and wait for **On exit**. Save your work and close all Revit windows. [How updates work](reference.md#updates-and-repair)

For a first installation or an upgrade from 0.4.7 or earlier, [download the 0.4.9 installer](../README.md#install-or-upgrade) and follow the steps below.

1. Check the unsigned installer's SHA-256 hash against the linked checksum file. Close Revit, run **GSI-Revit-Setup.exe**, select your Revit versions and choose **Install / Update**. Open a copy of a project for your first run.
2. Open the **GSI** tab. Use the selector on the left to change sections. If Revit has reached its tab limit, look on **Add-Ins**. The **Start** panel stays visible in every section.
3. Open [Language](languages.md) next to the section selector. Use the flags and names to choose English, Russian, German or Arabic (UAE). The guide uses English names. [Look up any translated button](button-index.md).
4. Hold **Shift** and click a tool to read its instructions without running it. Use [Ask GSI](ask-gsi.md) to search by the button name in your selected language or describe your task in English or Russian. Try “Which sheets contain my legend?”
5. Run a project tool or open [Account](account.md) to register with your name and email. Registration is free. Each project tool needs an internet connection to verify access. You can read the [User Guide](user-guide.md) offline.

[Tour the GSI tab](mode.md) · [Shared parameters and files](reference.md) · [Registration and privacy](reference.md#access-and-privacy)

## Try a task

| Task | Where to start |
| --- | --- |
| Check your first result | Draw two detail lines measuring 2 m and 3 m. Select both and run [Line Length](line-length.md). The total should be 5.0 m. |
| Compare a linked model with the host | Use [Compare Link Levels](link-levels.md) to find elevation differences between levels with matching names. |
| Mark doors by room | Choose the side of the opening in [Door Marks by Room](door-by-room.md). Review the proposed marks before applying them. |
| Trace two connected runs | Select two runs in the host model and use [Route Between](route-between.md) to inspect the intermediate connections. |
| Find a legend on sheets | Choose [Where Placed](where-placed.md) to list the sheets that contain the view, legend or schedule. |
| Check equipment before ordering | Run [Purchase Check](procurement-gaps.md) to find types with missing manufacturer, model or description data. |

**Preparing your first mechanical schedule?** On a test copy, follow the [HVAC overview](hvac.md). Check [System Name](system-name.md) and [Sort Order](sort-order.md), then choose a [Quantity](quantity.md) option. Use [Populate Schedule Fields](populate-schedule-fields.md) to fill descriptions before you [Create Schedule](create-schedule.md). The preset hides rows with blank descriptions.

For a different workflow, explore the [Model section](general.md), [plumbing and fire protection](plumbing-fire.md) or [drawings and checks](schedules-qa.md).

## Find a section

Choose a link below to jump to the tools in that section. In Revit, select the same section from the **GSI** tab. Use **Ctrl+F** on this page to find an English button name.

| Group | Sections |
| --- | --- |
| Project | [Model](#model) · [Data](#data) · [Manage](#manage) |
| Building | [Building](#building) · [Envelope](#envelope) · [Space](#space) · [Structure](#structure) |
| Engineering | [MEP](#mep) · [Systems](#systems) · [Power](#power) · [Mechanical](#mechanical) · [Piping](#piping) |
| Drawings | [Views](#views) · [View Control](#view-control) · [Detail](#detail) · [Documentation](#documentation) |
| Publishing | [Sheets](#sheets) · [Schedules](#schedules) · [Issue](#issue) |
| Review | [Health](#health) · [QA](#qa) · [Coordination](#coordination) |

Each tool page gives the ribbon location, required inputs, three steps, an example and a check on the result. Tools shared across panels have a single page with both paths. Some lessons include a short video recorded with an earlier English interface.

## Model

Load links, follow element relationships and measure lines.

| Button | What it does |
| --- | --- |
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

[↑ Find another section](#find-a-section)

## Data

Copy, compare and exchange field values. Build a schedule from model data.

| Button | What it does |
| --- | --- |
| [Create Schedule](create-schedule.md) | Create a nine-column GSI schedule grouped by system and ordered by the sort key. |
| [Write Element IDs](write-element-ids.md) | Store the current Revit element ID as searchable text in GSI_ElementId. |
| [Write Floor](write-floor.md) | Label an element’s floor from the lowest point of its geometry. |
| [Write Room](write-room.md) | Write room information from an architectural link to point-based host elements. |
| [Fill Parameters](fill-parameters.md) | Use rules to write up to six existing instance or type parameters. |
| [Match Fields](match-fields.md) | Copy several instance text values from one approved example to other selected instances. |
| [Remap Values](map-values.md) | Update several legacy codes in one pass using an explicit replacement list. |
| [Fill by Priority](fallback-text.md) | Fill missing data from a preferred field with a second field as backup. |
| [Pad Codes](pad-codes.md) | Make numeric endings line up in a schedule without disturbing the prefix. |
| [Label Template](build-label.md) | Build consistent text labels with prefixes, separators and repeated field values. |
| [Swap Fields](swap-fields.md) | Correct an import that put two sets of text in each other's fields. |
| [Copy Field](copy-field.md) | Write the displayed value of one instance field into a text field. |
| [Join Fields](join-fields.md) | Combine two instance fields into a single label. |
| [Extract Text](split-field.md) | Take the part of a value before or after a delimiter. |
| [Find and Replace](replace-text.md) | Replace literal text in a selected instance field. |
| [Clean Text](clean-text.md) | Trim spaces or standardise the case of instance text. |
| [Number by Field](sort-number.md) | Assign successive codes in the order of an existing text field. |
| [Number by Position](spatial-number.md) | Number a selection in model coordinate order or by element ID. |
| [Compare Fields](compare-fields.md) | Find conflicting values or missing fields on selected instances. |
| [Count by Value](value-counts.md) | Group selected items by a parameter and inspect each group. |
| [Export Text](export-text.md) | Export one writable instance field for editing in a spreadsheet. |
| [Import Text](import-text.md) | Review and apply edits from the matching Export Text table. |
| [Schedule Builder](schedule-builder.md) | Make a custom schedule with your own field selection and column order. |
| [Import Excel](import-excel.md) | Copy a worksheet or range into an editable Revit schedule header. |

[↑ Find another section](#find-a-section)

## Manage

Inspect families, worksets, parameter bindings, links and filters.

| Button | What it does |
| --- | --- |
| [Family Usage](family-usage.md) | Count instances and types for each loadable family in the host. |
| [Unplaced Types](unused-symbols.md) | Identify loadable family types with no placed instances. |
| [Rename Types](rename-symbols.md) | Replace text in type names within one loadable family. |
| [Duplicate Types](duplicate-symbols.md) | Create variants of selected family types with a common suffix. |
| [Change Family Type](swap-symbols.md) | Switch selected family instances to another type in the same family. |
| [Workset Loads](workset-loads.md) | Count loaded model elements on each user workset. |
| [Move to Workset](move-workset.md) | Reassign selected model instances to an open user workset. |
| [Create Worksets](create-worksets.md) | Create several user worksets from one list. |
| [Element Owners](element-owners.md) | See who owns, created and last changed selected items. |
| [Workset Visibility](workset-graphics.md) | Change workset visibility on the active view. |
| [Host to Item](host-to-item.md) | Bring a host instance's text into the schedule of a hosted family. |
| [Room to Item](room-to-item.md) | Populate component schedules with the room data for a specific phase. |
| [Match by Key](match-by-key.md) | Transfer text across two categories using a shared code instead of a spatial relationship. |
| [Field Bindings](field-bindings.md) | Inspect category bindings and shared parameter identifiers. |
| [Name Conflicts](field-collisions.md) | Detect different instance parameter IDs that share a name. |
| [Required Fields](required-fields.md) | Check several required instance fields together. |
| [Type to Instance](type-to-instance.md) | Copy a displayed type value into an instance text field. |
| [Stamp Text](stamp-text.md) | Write the same text to a parameter on selected instances. |
| [Link Status](link-health.md) | Review Revit link types, loading status and attachment mode. |
| [Link Positions](link-positions.md) | Check the position, rotation and pin state of Revit links. |
| [Pin Links](pin-links.md) | Lock chosen Revit links in their current positions. |
| [Stacked Links](link-overlaps.md) | Find repeated placements of one Revit link type. |
| [Compare Link Levels](link-levels.md) | Compare elevations of same-name host and linked levels. |
| [Save Selection Filter](save-filter.md) | Store a native selection filter in the Revit project. |
| [Edit Filter Members](edit-filter-set.md) | Add or remove selected objects in a saved selection filter. |
| [Filter Usage](filter-usage.md) | Count where project filters are used by views and templates. |
| [Test Filter Rules](test-filter.md) | Test selected elements against an existing parameter filter. |
| [Filter Visibility](filter-visibility.md) | Show or hide matches of applied filters on the current view. |

[↑ Find another section](#find-a-section)

## Building

Review room areas, openings, wall quantities, datums and materials.

| Button | What it does |
| --- | --- |
| [Room Areas](room-area-book.md) | Check net room areas by level and department. |
| [Room Boundaries](room-edges.md) | Trace the elements enclosing selected rooms at the finish face. |
| [Skirting Length](skirting-length.md) | Estimate skirting from the room perimeter less door widths. |
| [Copy Room Finishes](room-finish-kit.md) | Copy floor, wall, ceiling and base finish descriptions from a sample room. |
| [Assign Department](room-department.md) | Set a department on several rooms in one reviewed batch. |
| [Opening Data](opening-data.md) | Find incomplete door and window data before issuing an opening schedule. |
| [Door Room Gaps](door-room-gaps.md) | Find interior doors whose room relationships need attention before room-based numbering. |
| [Door Connections](door-connections.md) | See the rooms on both sides of doors in a chosen phase. |
| [Door Marks by Room](door-by-room.md) | Give unmarked doors a mark based on the adjacent room number. |
| [Check Sill Heights](window-sills.md) | Find windows outside the intended sill height range. |
| [Opening Sizes](opening-sizes.md) | Compare nominal width and height for doors and windows. |
| [Opening Orientation](opening-compass.md) | Check which way door and window families face in plan. |
| [Wall Layers](wall-build-up.md) | Read the material, function and thickness of each layer in a basic wall type. |
| [Wall Inserts](wall-inserts.md) | Find the openings, hosted components and embedded walls in selected walls. |
| [Wall Quantities](wall-quantities.md) | Review length, area and volume totals by basic wall type. |
| [Wall Constraints](wall-constraints.md) | Compare nominal base and top constraints for basic walls. |
| [Room Bounding](wall-bounding.md) | Turn Room Bounding on or off for selected basic walls. |
| [Storey Heights](storey-heights.md) | Review vertical intervals between consecutive project levels. |
| [Grid Spacing](grid-bays.md) | Check the perpendicular spacing of consecutive parallel grids. |
| [Pin Grids and Levels](pin-datums.md) | Protect chosen grids and levels against accidental movement. |
| [Grid Offsets](grid-offsets.md) | Measure the plan distance from insertion points to two straight grids. |
| [Elements by Level](level-load.md) | Find model instances assigned directly to a particular level. |
| [Material Takeoff](material-totals.md) | Total the area and volume of one material within a selection. |
| [Paint Area](painted-faces.md) | Check the area of paint applied directly to faces. |
| [Find Material Uses](material-owners.md) | Locate model elements that use a chosen material as geometry or paint. |
| [Missing Material Class](unclassified-materials.md) | Find materials whose Class field is empty. |
| [Floor Quantities](floor-quantities.md) | Review floor area and volume by assigned level. |

[↑ Find another section](#find-a-section)

## Envelope

Inspect roofs, curtain walls, doors, windows and floor assemblies.

| Button | What it does |
| --- | --- |
| [Wall Functions](wall-functions.md) | Identify the model function assigned to each wall type in use. |
| [Wall Ratings](wall-fire.md) | Check the fire rating text recorded on wall types. |
| [Stacked Wall Parts](stacked-walls.md) | Identify component walls inside each stacked wall. |
| [Wall End Joins](wall-joins.md) | Locate basic walls with disallowed joins at either end. |
| [Wall Reference Lines](wall-references.md) | Audit the location line used when positioning basic walls. |
| [Curtain Grid Counts](curtain-layouts.md) | Review curtain wall grid complexity by host wall. |
| [Curtain Panel Sizes](panel-sizes.md) | Inspect individual curtain panel dimensions in millimetres. |
| [Panel Type Mix](panel-mix.md) | Count distinct infill types on each curtain wall. |
| [Mullion Lengths](mullion-runs.md) | Sum mullion lengths for each curtain wall. |
| [Curtain Wall Doors](curtain-doors.md) | Locate door instances replacing curtain panels. |
| [Roof Areas](roof-takeoff.md) | Compare reported roof areas and totals by type. |
| [Roof Elevations](roof-heights.md) | Check the lowest and highest bounds of each roof. |
| [Roof Layers](roof-build-up.md) | Read nominal layers and materials of used roof assemblies. |
| [Roof Perimeters](roof-edges.md) | Estimate roof edge runs from reported perimeter parameters. |
| [Roof Windows](roof-glazing.md) | Identify window families hosted directly by roofs. |
| [Door Handing](swing-audit.md) | Audit mirrored doors and family hand and facing flip states. |
| [Door and Wall Ratings](door-ratings.md) | Compare stored door rating labels with their wall hosts. |
| [Window Head Levels](window-heads.md) | Review window head heights relative to the family level. |
| [Opening Hosts](opening-hosts.md) | Identify the element hosting each door and window. |
| [Narrow Doors](narrow-doors.md) | Find doors below a user-defined nominal width. |
| [Floor Layers](floor-layers.md) | Review floor layer materials and nominal thicknesses. |
| [Slab Offsets](floor-offsets.md) | Check assigned vertical offsets of floor instances. |
| [Slab Perimeters](slab-perimeters.md) | Measure reported floor perimeter runs. |
| [Ceiling Takeoff](ceiling-areas.md) | Measure modelled ceiling area by ceiling type. |
| [Ceiling Offsets](ceiling-heights.md) | Compare nominal ceiling height settings by reference level. |

[↑ Find another section](#find-a-section)

## Space

Check room access and finishes, review heights and compare areas.

| Button | What it does |
| --- | --- |
| [Repeated Room Numbers](room-duplicates.md) | Find repeated nonblank room numbers in one phase. |
| [Default Room Names](room-names.md) | Locate rooms with empty, default or user-specified placeholder names. |
| [Occupancy Register](room-occupants.md) | Review the Occupancy field and its distribution across rooms. |
| [Room Number Rules](room-codes.md) | Check numbers against the expected prefix for one phase. |
| [Fill Occupancy](fill-occupancy.md) | Fill empty room Occupancy fields with one designation. |
| [Room Base Offsets](room-offsets.md) | Identify rooms above or below their base level. |
| [Room Upper Limits](room-tops.md) | Inspect room upper levels and limit offsets. |
| [Room Volumes](room-volumes.md) | Sum computed room volumes and locate unavailable values. |
| [Room Heights](room-heights.md) | Compare nominal room heights before bounding geometry is applied. |
| [Small Rooms](small-rooms.md) | Find enclosed rooms smaller than a specified area. |
| [Doors per Room](door-counts.md) | Count door associations and find rooms with no associated doors. |
| [Room Neighbours](room-neighbors.md) | List adjacent rooms connected by a door. |
| [Room Clusters](room-islands.md) | Identify separate groups of rooms connected by door chains. |
| [Windows per Room](room-windows.md) | Locate rooms with no associated window and count window instances. |
| [Window to Floor Ratio](room-daylight.md) | Estimate nominal window opening area relative to room floor area. |
| [Finish Conflicts](finish-conflicts.md) | Catch inconsistent finish specifications in rooms with the same name. |
| [Missing Room Finishes](finish-gaps.md) | Find missing floor, ceiling, wall and base finish entries. |
| [Floor Finish Totals](floor-finish-areas.md) | Sum room areas by floor finish text. |
| [Ceiling Finish Totals](ceiling-finish-areas.md) | Estimate ceiling finishes from room area and finish descriptions. |
| [Wall Finish Totals](wall-finish-areas.md) | Estimate gross room wall finish areas from perimeter and height. |
| [Fill Base Finish](fill-base-finish.md) | Set missing room base finish descriptions on selected rooms. |
| [Area Scheme Register](area-register.md) | Review the total of enclosed areas in a selected area scheme. |
| [Area Placement Issues](area-gaps.md) | Locate unplaced and unenclosed area elements. |
| [Repeated Area Numbers](area-duplicates.md) | Check for repeated area numbers within one scheme. |
| [Area Boundary Lengths](area-boundary-runs.md) | Measure perimeter runs of enclosed area elements. |
| [Area Shares](area-ratios.md) | Compare each enclosed area with its scheme total. |

[↑ Find another section](#find-a-section)

## Structure

Review framing, columns, foundations and reinforcement.

| Button | What it does |
| --- | --- |
| [Beam Lengths](beam-lengths.md) | Compare location curve lengths with the cut lengths reported by Revit. |
| [Framing Nodes](beam-junctions.md) | Find framing members whose axis endpoints are within 2 mm of one another in 3D. |
| [Beam Slopes](beam-slopes.md) | Compare framing axis angles, plan runs and signed changes in elevation. |
| [Framing Usage](beam-usage.md) | Group structural framing by the Structural Usage field and inspect a group. |
| [Number Beams](beam-marks.md) | Assign consecutive instance marks to structural framing with blank marks. |
| [Column Levels](column-spans.md) | List base and top level constraints with offsets for structural columns. |
| [Column Stacks](column-stacks.md) | Find point-based columns aligned within 2 mm in plan and compare successive model bounds. |
| [Column Tilt](column-tilt.md) | Measure deviation from vertical for structural columns with a bounded location curve. |
| [Column Rotation](column-orientation.md) | Check the plan orientation of structural column families relative to the model X axis. |
| [Mark by Grid](column-grid-marks.md) | Fill blank structural column marks from the Revit Column Location Mark field. |
| [Foundation Volume](footing-volume.md) | Total reported foundation volumes by instance type. |
| [Foundation Depths](footing-levels.md) | Read bottom and top Z coordinates and vertical extents of foundation bounds. |
| [Foundation Hosts](footing-hosts.md) | Identify host walls and other parent elements of structural foundations. |
| [Overlapping Bounds](footing-overlap.md) | Find foundation pairs with a positive intersection of their model bounding boxes. |
| [Foundation Materials](footing-materials.md) | Group non-paint material volumes by material across structural foundations. |
| [Bar Inventory](rebar-inventory.md) | Count reinforcement bars by type and inspect set quantities, shapes and partitions. |
| [Rebar Hosts](rebar-hosts.md) | Find the host elements for standard reinforcing bar sets or list the sets on each host. |
| [Bar Lengths](rebar-lengths.md) | Sum reported lengths across reinforcement sets and calculate the mean length per bar. |
| [Bar Layout](rebar-spacing.md) | Inspect layout rules, bar spacing and excluded positions in reinforcement sets. |
| [Set Partition](rebar-partition.md) | Change the numbering partition on selected standard reinforcing bar sets. |

[↑ Find another section](#find-a-section)

## MEP

Prepare mechanical and plumbing quantities, descriptions and schedules.

| Button | What it does |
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
| [Service Takeoff](service-takeoff.md) | Summarise lengths and component counts for a selected section of an installation. |
| [Populate Schedule Fields](populate-schedule-fields.md) | Map ventilation and heating family data into the GSI schedule fields. |
| [Number Fire Dampers](number-fire-dampers.md) | Classify damper types and assign numbers to their instances. |
| [Number Air Terminals](number-air-terminals.md) | Assign terminal identifiers in a continuous or system-based series. |
| [Asset Marks](room-asset-marks.md) | Fill blank marks on selected mechanical units using their MEP space numbers. |
| [Purchase Check](procurement-gaps.md) | Find incomplete and ambiguous product records before ordering building services equipment. |
| [Propagate Parameter](propagate-parameter.md) | Copy a value from equipment or a fitting along selected connected pipe branches. |
| [Create Schedule](create-schedule.md) | Create a nine-column GSI schedule grouped by system and ordered by the sort key. |

[↑ Find another section](#find-a-section)

## Systems

Trace connected runs, inspect ports and check insulation.

| Button | What it does |
| --- | --- |
| [System Continuity](system-breaks.md) | Check connected ends for mismatched or absent system assignments. |
| [Route Between](route-between.md) | Find one path with the fewest connections between two runs. |
| [Follow Branch](branch-walk.md) | Identify a branch without following every outlet at a junction. |
| [Route Islands](route-islands.md) | Separate the selected network into connected groups. |
| [Route Loops](route-loops.md) | Locate the members of closed physical paths in a selection. |
| [Level Crossings](riser-crossings.md) | List each level plane crossed by a straight selected run. |
| [Equipment Ports](missing-services.md) | Locate open mechanical ports on units and plumbing fixtures that need review. |
| [Family Port Check](family-port-audit.md) | Identify family instances with coincident or nonpositive mechanical connector dimensions. |
| [Port Schedule](port-schedule.md) | Read connector locations and dimensions without opening the family editor. |
| [Port Gaps](port-gaps.md) | Find free ends near each other that may need a connection. |
| [Port Mismatches](port-mismatch.md) | Compare profiles at the two sides of a physical joint. |
| [Junction Map](junction-map.md) | Find branch points and read the IDs of attached elements. |
| [Equipment Services](equipment-services.md) | Review which services connect to the ports of a device. |
| [Length by System](system-lengths.md) | Total selected run lengths by category and displayed system name. |
| [Cut List](cut-list.md) | Count straight pieces by Revit type, size and rounded length. |
| [Pipe Capacity](water-capacity.md) | Estimate the internal volume of selected rigid pipes in litres. |
| [Fitting Takeoff](fitting-takeoff.md) | Count selected fittings with matching types and port profiles. |
| [Terminal Flows](terminal-flows.md) | Sum recorded air terminal flows by displayed system name. |
| [Run Elevations](run-elevations.md) | Read both centreline end heights relative to one chosen level. |
| [Duct Aspect Ratio](aspect-check.md) | Find rectangular ducts above a chosen side ratio. |
| [Bend Angles](bend-angles.md) | Measure changes of direction from the port axes of selected fittings. |
| [Flex Allowance](flex-allowance.md) | Compare flexible run length with the direct distance between its ends. |
| [Axis Spacing](parallel-spacing.md) | Measure perpendicular axis spacing and longitudinal overlap for two runs. |
| [Jacket Continuity](insulation-steps.md) | Compare insulation across elbows, tees and other connected fittings. |
| [Bare Runs](bare-runs.md) | Locate selected rigid pipes and ducts without external insulation. |
| [Insulation List](insulation-list.md) | Check the external insulation type and thickness on selected hosts. |
| [Add Insulation](add-jacket.md) | Create external insulation on the selected bare rigid runs. |
| [Match Insulation](match-jacket.md) | Copy an existing external layer type and thickness to other insulated runs. |
| [Duct Lining](lining-check.md) | Review internal duct lining independently of external insulation. |

[↑ Find another section](#find-a-section)

## Power

Review circuits, panels, lighting and cable containment.

| Button | What it does |
| --- | --- |
| [Circuit Rooms](panel-trace.md) | Map power circuits to rooms using their actual connected load elements. |
| [Circuit Extents](panel-exceptions.md) | Locate circuits spanning rooms or levels and loads on a different level from their board. |
| [Circuit Members](circuit-members.md) | Select the load elements served by one power circuit. |
| [Circuit Paths](circuit-paths.md) | Review power circuit lengths and routing modes recorded by Revit. |
| [Missing Panels](missing-panels.md) | Find host power circuits without base equipment. |
| [Stamp Circuits](stamp-circuits.md) | Fill blank device Comments with panel names and circuit numbers. |
| [Prefix Loads](circuit-prefix.md) | Add a common prefix to power circuit load names. |
| [Panel Directory](panel-directory.md) | Review each host panel and its outgoing power circuits. |
| [Feeder Chain](feeder-chain.md) | Follow a panel back through the upstream power circuits in the model. |
| [Panel Schedules](panel-schedules.md) | Check panel schedule coverage and drawing sheet placement. |
| [Panel Names](panel-names.md) | Find empty and repeated electrical panel names. |
| [Idle Panels](idle-panels.md) | Find electrical equipment with no outgoing power circuits. |
| [Light Coverage](light-coverage.md) | Audit room lighting counts including rooms without a fitting or a particular fixture type. |
| [Lights by Room](lighting-by-room.md) | Count lighting fixtures assigned to each host room. |
| [Device Heights](device-heights.md) | Check insertion point offsets above the assigned level for electrical and lighting fixtures and lighting devices. |
| [Lights Outside](lights-outside.md) | Find lighting fixtures without an assigned host room in the last phase. |
| [Switch Groups](switch-groups.md) | Group lighting fixtures and lighting devices by Switch ID and inspect unmatched groups. |
| [Uncircuited Devices](unused-devices.md) | Locate power-capable lighting and electrical fixtures outside power circuits. |
| [Raceway Lengths](raceway-lengths.md) | Total cable tray and conduit centreline lengths by assigned level, type and size. |
| [Raceway Fittings](raceway-fittings.md) | Review end connector counts and open ports on conduit and cable tray fittings. |
| [Vertical Runs](raceway-rises.md) | Find vertical tray and conduit segments and measure their end elevations. |
| [Sloped Runs](raceway-slopes.md) | Identify sloped tray and conduit segments and report their geometric grade. |
| [Raceway Marks](raceway-keys.md) | Fill blank cable tray and conduit Mark values with a prefix and a sequence. |

[↑ Find another section](#find-a-section)

## Mechanical

Compare space loads, ventilation, terminals, ducts and equipment.

| Button | What it does |
| --- | --- |
| [Room and Space](space-room-sync.md) | Find space numbers and names that disagree with associated room labels. |
| [Space Occupancy](space-occupancy.md) | Find how much floor area is available per recorded occupant. |
| [Thermal Demand](space-loads.md) | Compare calculated heating and cooling loads with their design counterparts. |
| [Lighting Demand](space-lighting.md) | Compare actual and design lighting loads and identify discrepancies by space. |
| [Equipment Demand](space-power.md) | Audit actual power loads against the design power budget in each MEP space. |
| [Zone Totals](space-zones.md) | Aggregate MEP space area, occupants and actual supply by recorded zone name. |
| [Air Budget](space-air-check.md) | Compare space design flows with assigned terminal totals for supply, return and exhaust. |
| [Net Airflow](air-balance.md) | Find the difference between supply air and total return plus exhaust in each space. |
| [Supply Shortfall](supply-deficit.md) | Locate spaces with less actual supply air than specified or no actual flow value. |
| [Supply Air Changes](air-changes.md) | Estimate hourly air changes from actual supply and the modelled space volume. |
| [Outdoor Air Share](outdoor-share.md) | Compare the outdoor air field with the design supply rate. |
| [Air per Area](air-intensity.md) | Normalise actual supply flow by the floor area of each MEP space. |
| [Terminal Assignments](terminal-map.md) | Trace air terminals to their MEP spaces and displayed duct systems. |
| [Silent Terminals](terminal-flow-gaps.md) | Find air terminals whose recorded flow is blank, zero or negative. |
| [Terminal Spacing](terminal-crowding.md) | Locate pairs of terminal insertion points within 300 mm in three dimensions. |
| [Area per Terminal](terminal-density.md) | Compare host space areas against the number of assigned air terminals. |
| [Terminal Height Spread](terminal-heights.md) | Find MEP spaces with air terminal insertion points at differing elevations. |
| [Hydraulic Diameter](hydraulic-size.md) | Compare hydraulic diameters of rigid round and rectangular ducts. |
| [Duct Loss Rate](duct-pressure.md) | Rank rigid ducts by the magnitude of their pressure drop per metre. |
| [Idle Ducts](duct-flow-gaps.md) | Find rigid duct runs without a usable airflow calculation. |
| [Duct Undersides](duct-clear-height.md) | Find the lowest model bounding edge of each duct above its reference level. |
| [Vertical Duct Totals](duct-rises.md) | Total nearly vertical straight duct lengths by displayed system name. |
| [Equipment by Space](equipment-spaces.md) | Locate mechanical equipment and identify its host MEP space and mark. |
| [Missing Product Data](equipment-records.md) | Find mechanical equipment types missing manufacturer or model data. |
| [Equipment Offsets](equipment-elevations.md) | Review mechanical equipment insertion elevations relative to their assigned levels. |
| [Equipment by Level](equipment-instances.md) | Count mechanical units by level and family type for procurement review. |
| [Equipment Overlaps](equipment-clearance.md) | Find mechanical equipment pairs with positive overlap of their three model bounding extents. |

[↑ Find another section](#find-a-section)

## Piping

Inspect pipework, plumbing fixtures, sprinklers and clearances.

| Button | What it does |
| --- | --- |
| [Pipe Wall Thickness](pipe-walls.md) | Derive pipe wall thickness from the modelled inside and outside diameters. |
| [Pipe Surface Area](pipe-skin.md) | Estimate the external cylindrical area of rigid pipe by system for finish quantities. |
| [Pipe Invert Ends](pipe-invert.md) | Review internal bottom elevations at both ends of straight nonvertical pipes. |
| [Segment Quantities](pipe-segments.md) | Summarise pipe length by segment assignment and recorded material. |
| [Nominal vs Bore](pipe-bore.md) | Compare the actual inside flow area with a circle based on nominal pipe diameter. |
| [Drain Direction](drain-direction.md) | Find sanitary pipes rising along the modelled flow direction. |
| [Pipe Speed Limit](pipe-velocity.md) | Find pipes whose recorded speed exceeds a chosen review threshold. |
| [Pipe Loss Rate](pipe-loss.md) | Rank rigid pipe runs by the magnitude of recorded pressure loss per metre. |
| [Idle Pipes](pipe-flow-gaps.md) | Locate rigid pipes with unavailable or effectively zero flow values. |
| [Reynolds Ranking](pipe-reynolds.md) | Rank pipe runs using Reynolds numbers already stored by Revit. |
| [Fluid Consistency](pipe-fluids.md) | Detect systems with multiple displayed fluid or temperature combinations. |
| [Fixture Coverage](fixture-coverage.md) | Find host rooms with no matching plumbing fixtures, including rooms with no devices. |
| [Device Marks](room-device-marks.md) | Fill blank fixture marks using host room numbers and separate category sequences. |
| [Fixture Assignments](fixture-rooms.md) | Review plumbing fixtures against architectural rooms and instance marks. |
| [Fixture Mounting Heights](fixture-heights.md) | Compare plumbing fixture insertion offsets within each type and level. |
| [Fixture Unit Loads](fixture-units.md) | Review fixture unit fields recorded on pipe runs for cold, hot and waste services. |
| [Fixture Mix by Room](fixture-counts.md) | Compare plumbing fixture quantities and family types across host rooms. |
| [Unhosted Fixtures](fixture-hosts.md) | Identify plumbing fixtures without a direct host element. |
| [Sprinkler Assignments](sprinkler-map.md) | Locate sprinklers by last-phase host MEP space and pipe system. |
| [Nearby Sprinklers](head-proximity.md) | Find sprinkler insertion points within 100 mm of each other in three dimensions. |
| [Sprinkler Elevations](head-heights.md) | Review the insertion elevation of each sprinkler relative to its level and the model origin. |
| [Area per Sprinkler](head-density.md) | Summarise space area and modelled sprinkler count by host MEP space. |
| [Mixed Sprinkler Types](head-types.md) | Find MEP spaces with multiple sprinkler family types. |
| [Riser Axes](pipe-risers.md) | Group nearly vertical straight pipe segments by plan position and system name. |
| [Pipe Undersides](pipe-clearance.md) | Rank the lowest exterior bounds of rigid pipes above their assigned levels. |
| [Accessory Register](pipe-accessories.md) | Summarise pipe accessories by displayed system and family type. |
| [Reducer Sizes](reducer-pairs.md) | Identify pipe fittings with two round end connectors of different diameters. |
| [Pipe Crossing Gaps](pipe-crossings.md) | Screen straight pipes with intersecting plan axes for small vertical gaps. |

[↑ Find another section](#find-a-section)

## Views

Create views and check scales, templates, crops and placement.

| Button | What it does |
| --- | --- |
| [Plans by Scope](plans-by-scope.md) | Create missing dependent floor plans for a set of scope boxes. |
| [Plan Name Pattern](name-by-level.md) | Rename floor plans from the names of their associated levels. |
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

[↑ Find another section](#find-a-section)

## View Control

Review scope boxes, dependent views, crops and view settings.

| Button | What it does |
| --- | --- |
| [Scope Box Usage](scope-usage.md) | Trace each scope box to the model views that use it. |
| [Scope Box Sizes](scope-extents.md) | Measure the model-aligned extents of every host scope box in metres. |
| [Missing Scope Boxes](unscoped-views.md) | Find views with an available scope box field set to None. |
| [Shared Scope Conflict](scope-conflicts.md) | Find dependent views of the same primary that use the same non-empty scope box. |
| [Assign Scope Box](assign-scope.md) | Apply one existing scope box to several eligible model views. |
| [Crop Settings](crop-states.md) | Review whether each model view is cropped and whether its crop border is visible. |
| [Crop on Paper](crop-sizes.md) | Estimate the width and height of an active crop at its drawing scale. |
| [Annotation Crop](annotation-crops.md) | Check where annotation cropping is enabled and whether the model crop is active. |
| [Crop Borders](crop-borders.md) | Show or hide crop frames across multiple model views. |
| [Enable Crops](enable-crops.md) | Activate existing crop regions on views where cropping is off. |
| [Match Display](match-presentation.md) | Transfer scale, detail level and visual style between floor plans. |
| [Match Underlay](match-underlay.md) | Use one reference storey as the underlay on multiple floor plans. |
| [Match Range](match-range.md) | Transfer the relative view range to other floor plans. |
| [Template Controls](template-controls.md) | Inspect which parameters each view template includes or excludes. |
| [Compare Controls](compare-controls.md) | Compare the Include checkboxes of two view templates. |
| [Views Without Template](untemplated-views.md) | List model views with no assigned view template. |
| [Detail by Scale](detail-levels.md) | Review display detail levels alongside drawing scales. |
| [Set Detail Level](set-detail-level.md) | Set a common display detail level across independent model views. |
| [Dependent View Map](dependent-map.md) | Group dependent views under each primary view. |
| [Missing Sheet Parts](off-sheet-children.md) | Identify dependent views left out of a partially placed group. |
| [Section Box Sizes](section-boxes.md) | Find 3D views with active section boxes and compare their local dimensions. |
| [View Phasing](view-phases.md) | Compare the phase and phase filter used by each model view. |
| [Set View Phase](set-view-phase.md) | Change the construction phase of several independent views without changing their phase filter. |

[↑ Find another section](#find-a-section)

## Detail

Edit notes and tags, check dimensions and inspect linework.

| Button | What it does |
| --- | --- |
| [Find Notes](find-notes.md) | Find a word or phrase in Revit text notes and identify their views. |
| [Note Capitals](note-case.md) | Apply or remove all caps formatting without retyping notes. |
| [Text Box Width](note-width.md) | Give selected notes the same printed width and wrap their text. |
| [Align Notes](align-notes.md) | Line up text anchors in a row or column in the active view. |
| [Stacked Notes](note-duplicates.md) | Find notes with matching text at nearly identical anchor positions. |
| [Replace Notes](replace-notes.md) | Correct the same phrase across drawing notes without retyping each note. |
| [Change Note Type](remap-notes.md) | Standardise placed text notes across views by switching types. |
| [Align Tags](align-tags.md) | Move independent tag heads onto one common row or column. |
| [Distribute Tags](space-tags.md) | Space independent tag heads evenly between the outer two heads. |
| [Orphaned Tags](orphan-tags.md) | Find independent tags whose linked hosts Revit reports as missing. |
| [Tagged Elements](tag-targets.md) | Find the local elements referenced by selected independent tags. |
| [Missing Tags](untagged-items.md) | Find host model elements in a category with no independent tag in this view. |
| [Reset Dimension Text](reset-dim-text.md) | Return movable dimension labels to their default positions. |
| [Dimension Affix](dimension-affix.md) | Set or remove a prefix or suffix on selected linear dimension values. |
| [Dimension Locks](dimension-locks.md) | Review locked values and equality constraints on linear dimensions. |
| [Witness References](dimension-witnesses.md) | Identify the elements behind the witness lines of selected dimensions. |
| [Short Dimension Spans](crowded-dimensions.md) | Flag linear dimensions with very little space on paper for the label. |
| [Detail Line Style](line-style.md) | Apply one existing line style to selected detail curves. |
| [Lengths by Style](detail-lengths.md) | Total the model lengths of detail curves by line style in this view. |
| [Coincident Lines](overlaid-lines.md) | Find straight detail lines with both endpoints in nearly the same positions. |
| [Endpoint Gaps](line-gaps.md) | Locate small nonzero gaps between endpoints of straight detail lines. |
| [Parallel Lines](parallel-copies.md) | Create offset copies of selected straight detail lines in the same view. |
| [Colour Outlines](mark-elements.md) | Override projection and cut line colours for selected items in one view. |
| [Reset Overrides](reset-graphics.md) | Clear individual graphic overrides for selected elements in this view. |
| [Hide Across Views](hide-by-selection.md) | Individually hide selected host model elements in several independent views. |
| [Unhide Across Views](unhide-picked.md) | Remove individual hides for selected model elements in several views. |
| [Drawing Contents](detail-inventory.md) | Inspect the view-specific items that make up the active drawing. |

[↑ Find another section](#find-a-section)

## Documentation

Find drawing inconsistencies and review sheet layouts and redlines.

| Button | What it does |
| --- | --- |
| [Text Fonts](font-inventory.md) | List the fonts, nominal heights and usage of placed text types. |
| [Small Notes](small-notes.md) | Find notes below a chosen paper text height. |
| [Multiple Leaders](leader-counts.md) | Check notes that point to more than one location. |
| [Unfinished Notes](placeholder-notes.md) | Locate placeholder fragments before issuing drawings. |
| [Long Notes](long-notes.md) | Identify unusually long notes before reviewing drawing readability. |
| [Dimension Styles](dimension-types.md) | Count the dimensions and views that use each dimension type. |
| [Zero Segments](zero-dimensions.md) | Flag linear dimensions with an effectively zero measured length. |
| [Chain Totals](chain-totals.md) | Add the measured spans of each multi-segment linear dimension. |
| [Above and Below](dimension-extras.md) | Review text added above or below linear dimension values. |
| [Linked References](linked-witnesses.md) | Find linear dimensions whose references point into a linked model. |
| [Missing Legend](missing-legend.md) | Find real sheets that do not contain a chosen legend. |
| [Legend Drift](legend-drift.md) | Compare legend centres relative to title block insertion points. |
| [Drafting Contents](drafting-contents.md) | Count directly owned objects by category on every drafting view. |
| [Drafting CAD](drafting-cad.md) | Trace view-specific CAD files placed on drafting views. |
| [Blank Tags](empty-tags.md) | Locate readable independent tags that display no text or only question marks. |
| [Viewport Styles](port-type-usage.md) | Count placed viewports and sheets by viewport type. |
| [Viewport Centres](port-centres.md) | Measure drawing centre coordinates from each title block insertion. |
| [Schedule Parts](split-schedules.md) | Trace schedule placements and split segments by sheet. |
| [Pin Viewports](lock-ports.md) | Pin chosen ungrouped viewports to protect drawing placements. |
| [Pin Title Blocks](lock-borders.md) | Pin selected title block instances on real sheets. |
| [Sheet Notes](note-register.md) | Collect text notes placed directly on drawing sheets. |
| [Revision Blanks](revision-dates.md) | Flag project revisions missing dates or descriptions. |
| [Revision Contacts](revision-recipients.md) | Read the Issued By and Issued To entries for each revision. |
| [Off-Sheet Revisions](unused-revisions.md) | Locate revisions absent from the real sheet set. |
| [Untagged Clouds](cloud-tags.md) | Find revision clouds without independent local tag references. |
| [Repeat Notes](copy-sheet-notes.md) | Copy selected sheet notes at consistent positions relative to each title block. |

[↑ Find another section](#find-a-section)

## Sheets

Set up sheets, locate placed views and align viewports.

| Button | What it does |
| --- | --- |
| [Renumber Sheets](renumber-sheets.md) | Change sheet numbers as a sequence with a shared prefix and suffix. |
| [Title Block Text](border-text.md) | Set a consistent instance text value across title blocks. |
| [Sheet Name Pattern](name-sheets.md) | Build sheet names from sheet numbers and drawing credits. |
| [Rename Titles](rename-titles.md) | Replace text in sheet, view and schedule names or name sheets from their placed drawings. |
| [Create Sheets](new-sheets.md) | Create a sequence of blank sheets with one title block type and a shared name. |
| [Sheets from Views](sheets-from-views.md) | Place one unplaced drawing on each new sheet, ordered by view name. |
| [Convert Placeholders](build-placeholders.md) | Turn reserved sheet entries into real drawing sheets with title blocks. |
| [Match Layout](match-layout.md) | Align viewport centres across sheets by their drawing detail numbers. |
| [Repeat Legend](repeat-legends.md) | Place the same legend on matching sheets using its position relative to the title block. |
| [Align Viewport Centres](align-viewports.md) | Move a viewport on each matching sheet to the same centre relative to its title block. |
| [Repeat Schedule](repeat-schedules.md) | Place a schedule on additional sheets at a matching insertion point. |
| [Where Placed](where-placed.md) | Find which sheets contain a view, legend or schedule. Spot unplaced views and open a matching sheet. |
| [Change Title Blocks](swap-title-blocks.md) | Replace one title block per sheet on a batch of drawings. |
| [Include Revision](include-revision.md) | Include an unissued revision on several sheets while keeping existing revisions. |
| [Sheet Audit](sheet-audit.md) | Flag missing or extra title blocks, empty layouts and viewport boxes outside sheet bounds. |
| [Sheet Contents](sheet-index.md) | List each drawing sheet with its placed views, scales and schedules. |

[↑ Find another section](#find-a-section)

## Schedules

Check schedule columns, filters and sorting. Adjust layout on sheets.

| Button | What it does |
| --- | --- |
| [Parameter Usage](schedule-usage.md) | Find host schedules that use a parameter, even in hidden and combined fields. |
| [Hidden Columns](hidden-columns.md) | See why a field exists in a schedule but never appears in its visible columns. |
| [Calculated Fields](calculated-columns.md) | Find formula, percentage and combined columns across schedules. |
| [Heading Conflicts](heading-conflicts.md) | Check whether a single parameter has different captions in different schedules. |
| [Edit Headings](edit-headings.md) | Set a consistent heading for a visible parameter column in several schedules. |
| [Filter Criteria](schedule-filters.md) | Trace the conditions that keep elements out of a schedule. |
| [Sorting Rules](schedule-order.md) | Read the sorting priority and group breaks of each schedule. |
| [Link Inclusion](linked-schedules.md) | Check which eligible schedules are set to include elements from linked models. |
| [Merged Rows](grouped-schedules.md) | Find schedules that can combine several elements in one row. |
| [Compare Schedules](compare-schedules.md) | Compare two schedules by field order, filters, sorting and display settings. |
| [Align Tables](line-up-schedules.md) | Align repeated schedule insertion points relative to matching title blocks. |
| [Table Bounds](schedule-bounds.md) | Find schedule boxes extending past a title block before printing. |
| [Table Overlaps](schedule-clashes.md) | Locate schedule overlaps with drawings or other schedules on sheets. |
| [Column Widths](column-widths.md) | Estimate the width a schedule needs on paper and identify oversized columns. |
| [Text Alignment](schedule-alignment.md) | Audit left, centre and right alignment in visible schedule columns. |
| [Set Width](fit-column-width.md) | Apply a paper width in millimetres to the same field in several schedules. |
| [Align Columns](align-columns.md) | Set the horizontal alignment of a parameter column across multiple schedules. |
| [Column Headers](schedule-headers.md) | Show or hide the column header row across schedules while keeping their title settings. |

[↑ Find another section](#find-a-section)

## Issue

Prepare revision records, check sheet data and review drawing titles.

| Button | What it does |
| --- | --- |
| [Revision Matrix](revision-matrix.md) | List the revision history of each drawing sheet with the number shown on that sheet. |
| [Cloud Register](cloud-register.md) | Trace revision clouds to their owner views and potential host sheets. |
| [Missing Revision](revision-gaps.md) | Find drawing sheets that omit a particular project revision. |
| [No Cloud](cloudless-issues.md) | Check additional sheet revisions for a missing cloud association. |
| [Draft Issues](draft-revisions.md) | List drawing sheets whose revision history includes unissued changes. |
| [Revision Order](revision-order.md) | Locate malformed revision dates and dates running backwards in project sequence. |
| [Sync Issue Dates](sync-issue-date.md) | Fill each sheet issue date from its own latest issued revision. |
| [Set Credits](sheet-credits.md) | Fill one credit field on several drawing sheets in one batch. |
| [Set Issue Date](sheet-date.md) | Set the issue date text on selected drawing sheets. |
| [Missing Credits](blank-credits.md) | Locate sheets with empty or unavailable built-in credit fields. |
| [Repeated Titles](duplicate-titles.md) | Find sheets that share a title despite differences in case or spacing. |
| [Sheet List](sheet-list-flag.md) | Include or exclude drawing sheets using Appears In Sheet List. |
| [Issue Preflight](issue-preflight.md) | Check drawing content, sheet fields, revisions and schedule placement together. |
| [Stamp Gaps](border-gaps.md) | Check that a required title block text parameter is present and filled. |
| [Detail Numbers](detail-sequence.md) | Renumber viewport details left to right in rows from the top of one sheet. |
| [Match Viewport Type](copy-port-type.md) | Apply one existing viewport type across selected drawing sheets. |
| [Viewport Overlap](port-overlaps.md) | Find pairs of viewport boxes that overlap on a sheet. |
| [Rotated Views](rotated-ports.md) | Identify viewports rotated on their sheets and read the direction. |
| [Mixed Scales](mixed-scales.md) | Find sheets that combine two or more drawing scales. |
| [Title on Sheet](set-drawing-title.md) | Set a custom Title on Sheet for placed views without renaming them in the browser. |
| [Reset Titles](clear-drawing-title.md) | Remove Title on Sheet overrides and restore the default view names. |
| [Repeat Captions](reused-captions.md) | Check for repeated view captions on the same sheet. |
| [Number Gaps](detail-gaps.md) | List missing positive detail numbers in the viewport sequence on each sheet. |
| [Paper Sizes](title-block-sizes.md) | List title block widths, heights and paper orientation in millimetres. |

[↑ Find another section](#find-a-section)

## Health

Locate unusual geometry, graphics, groups and design options.

| Button | What it does |
| --- | --- |
| [In-Place Families](in-place-objects.md) | Locate in-place family instances before reviewing model complexity. |
| [Distant Geometry](far-geometry.md) | Find model bounds extending too far from the internal origin on any axis. |
| [DirectShape Sources](direct-shapes.md) | Trace direct geometry back to its source application and external record. |
| [Model Text](model-letters.md) | Inspect physical lettering and extrusion depth in the host model. |
| [Temporary Elements](temporary-objects.md) | Identify model elements created and demolished during the same phase. |
| [Placed Images](image-locations.md) | Identify the view or sheet containing each placed raster image. |
| [Image Pixels](image-pixels.md) | Rank loaded image types by source pixel count. |
| [Unplaced Images](idle-images.md) | Identify image types with no direct drawing placements. |
| [Regions by View](region-density.md) | Rank drawings by the number of filled and masking regions. |
| [Masking Regions](masking-regions.md) | Find project masking regions that may obscure drawing information. |
| [Group Sizes](group-sizes.md) | Rank placed groups by the total direct member count of their type. |
| [Nested Groups](nested-groups.md) | Trace inner group instances to the groups that contain them. |
| [Group Differences](group-outliers.md) | Find instances of the same group type with unequal direct member counts. |
| [Option Counts](option-loads.md) | Compare element counts across design options and locate empty alternatives. |
| [Option Members](option-members.md) | Review the objects assigned to a chosen design option. |

[↑ Find another section](#find-a-section)

## QA

Inspect warnings, clashes, data quality and MEP connections.

| Button | What it does |
| --- | --- |
| [Clash Manager](clash-manager.md) | Locate reported clashes in 3D and track review decisions. |
| [Find by ID](find-by-id.md) | Find one or more elements in the active project using their numeric Revit IDs. |
| [Open Ends](open-ends.md) | Find unconnected end connectors on rigid and flexible ducts and pipes. |
| [Check GSI Fields](check-gsi-fields.md) | Check selected GSI fields on mechanical and plumbing elements. |
| [Quick Review](quick-review.md) | Run seven checks for Revit warnings, rooms and spaces, repeated marks, imported CAD, dimension overrides, title blocks and duct or pipe systems. |
| [Approved Values](allowed-values.md) | Locate codes that fall outside your project standard. |
| [Unique Codes](unique-codes.md) | Catch conflicting identifiers and blanks before issuing a schedule. |
| [Code Gaps](sequence-holes.md) | Find missing internal ranges within several prefixed number series. |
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
| [MEP Preflight](mep-readiness.md) | Find incomplete runs, fittings and accessories before a model handover. |

[↑ Find another section](#find-a-section)

## Coordination

Review CAD files, linked models, datums, phases and model warnings.

| Button | What it does |
| --- | --- |
| [CAD Source Files](cad-sources.md) | Check stored paths and instance counts for placed CAD source types. |
| [CAD Layers](cad-layers.md) | List layer subcategories belonging to one CAD instance. |
| [CAD Scale Factors](cad-scale.md) | Compare transform basis lengths across CAD placements. |
| [CAD Origin Z](cad-elevation.md) | Measure the transform origin elevation of each CAD instance. |
| [Pin CAD](lock-cad.md) | Pin ungrouped CAD placements without changing their source files. |
| [Nested Link Paths](nested-links.md) | Trace nested Revit link types up to their parent types. |
| [Link Phase Names](link-phases.md) | Find host phase names absent from one loaded link. |
| [Link Grid Check](link-grids.md) | Compare same-name straight grids after transforming a link into the host. |
| [Link Worksets](link-worksets.md) | Compare the host worksets assigned to a link instance and its type. |
| [Linked Room Count](link-rooms.md) | Count rooms and rooms with area by level in a linked document. |
| [Near Levels](level-pairs.md) | Find pairs of levels within 5 mm of one another. |
| [Building Storeys](storey-flags.md) | Review which levels have the Building Story flag enabled. |
| [Grid Rotation](grid-angles.md) | Locate straight grids rotated from internal X and Y axes. |
| [Near Grids](grid-spacing.md) | Locate nearly coincident parallel straight grids across the model. |
| [Missing Floor Plans](plan-coverage.md) | Find levels that have no associated floor plan. |
| [Phase Counts](phase-loads.md) | Count model items created in each project phase. |
| [Demolition List](demolition-log.md) | Compile the creation and demolition phases for removed objects. |
| [Phase Order](phase-sequence.md) | Audit missing phase references and demolition before creation. |
| [Host Phase Check](host-phase-gaps.md) | Find family instances whose planned lifetime exceeds their host lifetime. |
| [Phase Filter Usage](phase-filter-use.md) | Trace phase filters to the views that use them. |
| [Warning Hotspots](warning-hotspots.md) | Prioritise elements involved in multiple persistent warnings. |
| [Mirrored Families](mirrored-instances.md) | Review mirrored model family instances before ordering. |
| [Loose Equipment](unpinned-equipment.md) | Find unpinned mechanical and electrical equipment outside groups. |
| [Model Curve Totals](model-line-lengths.md) | Sum the lengths of bounded model curves by line style. |
| [Persistent IDs](unique-ids.md) | Export persistent Revit UniqueId strings for selected host elements. |

[↑ Find another section](#find-a-section)

## More help

[25 shared parameters and file formats](reference.md) · [Report an issue](https://github.com/GSI-BIM/GSI-Revit/issues)

Issues are public. Please include your Revit year, GSI version, tool name and steps to reproduce the problem. Leave out account details, registration keys, project files and client information.
