# Configuration Variables

Every ARES variable is a **MicroStation configuration variable**. Set them in MicroStation's configuration, or via the feature options dialogs and the [System & Config](System-and-Config) commands.

## Auto Lengths (removed)

The feature no longer exists — see [Auto Lengths](Auto-Lengths). Only these two variables remain, and **no code reads them**: they are kept so you can look up the trigger pattern your site used while converting old drawings by hand. Every other Auto Lengths variable was either removed or moved to its new owner's section below.

| Variable | Default | Purpose |
|----------|---------|---------|

## Zoning
| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_Zoning_Level` | *(empty)* | Source level(s) to buffer (`\|` separated). |
| `ARES_Zoning_Distance` | 2.0 | Buffer distance (m) for `RunZoning`. |
| `ARES_Zoning_Output_Level` | ARES_Zoning | Output level for zones (also read by Zone Export). |
| `ARES_Zoning_Output_Color` | 5 | Output color index. |
| `ARES_Zoning_Output_Style` | 0 | Output line style. |
| `ARES_Zoning_Output_Weight` | 4 | Output line weight. |

## Outline

Tight per-element zoning variant (`RunOutline` / `EditOutlineOptions`) with its own option set.

| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_Outline_Level` | *(empty)* | Source level(s) for `RunOutline` (`\|` separated). |
| `ARES_Outline_Distance` | 0.2 | Buffer distance (m) for `RunOutline`. |
| `ARES_Outline_Output_Level` | ARES_Outline | Output level for outlines. |
| `ARES_Outline_Output_Color` | 5 | Output color index. |
| `ARES_Outline_Output_Style` | 0 | Output line style. |
| `ARES_Outline_Output_Weight` | 4 | Output line weight. |

## Zone Export
| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_Zone_Export_Level` | *(empty)* | Restrict measured elements to these level(s) (`\|` separated); empty = all levels; non-existent names ignored. |
| `ARES_Zone_Export_Group_By` | Style | Grouping key: `Style`, `Level`, `Color`, or `ID` (one row per element). |
| `ARES_Zone_Export_Per_Zone` | False | Break each group down per zone (long format `Zone \| group \| length`, one row per zone×group; same-named zones stay separate rows, label cell visually merged). False = classic single global grouping. |
| `ARES_Zone_Export_Zone_Property` | *(empty)* | Custom property (one of the ItemTypes authored in the "ARES" DGNLib) carried by the zone element, whose value labels each zone. Empty or absent on a zone → `Zone 1`, `Zone 2`, … Used only when `ARES_Zone_Export_Per_Zone` is True. |
| `ARES_Zone_Export_Round` | 2 | Decimal places for exported lengths. |
| `ARES_Zone_Export_Use_Dialog` | True | Save dialog (True) vs auto timestamped path (False). |
| `ARES_Zone_Export_Sheet_Name` | Export | Worksheet tab name. |
| `ARES_Zone_Export_Excel_Visible` | False | Leave the workbook open/visible (True) vs silent (False). |

## Cable Report

One Excel row per cable — end markers, nature, length, trenching length per soil type; aerial cables on their own sheet (`ExportCableReport` / `EditCableReportOptions`). See [Cable Report](Cable-Report).

| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_CableReport_Cable_Level` | *(empty)* | **Required.** Level(s) holding the cables, aerial and underground (`\|` separated); non-existent names ignored, none existing aborts. |
| `ARES_CableReport_Zone_Level` | *(empty)* | Trenching-zone level; empty = `ARES_Outline_Output_Level`; no zones → no soil-type columns. |
| `ARES_CableReport_Repere_Property` | Repere | Custom property read off each end cell. |
| `ARES_CableReport_Nature_Property` | Nature | Custom property holding an underground cable's nature/type, read on the cable first, then its group. |
| `ARES_CableReport_Aerial_Nature_Property` | *(empty)* | Custom property holding an aerial cable's nature/type, read the same way; its cables go on their own sheet, never measured against a zone. Empty = no aerial sheet. |
| `ARES_CableReport_Longueur_Property` | Longueur | Custom property read off the cable's group for its total length. |
| `ARES_CableReport_Zone_Property` | Coupe_Type | Custom property read off each zone; one column per distinct value. |
| `ARES_CableReport_Search_Radius` | 2.0 | Search radius (master units) around each cable end for the Repere cell. |
| `ARES_CableReport_Cross_Factor` | 3.5 | Multiplies `ARES_Outline_Distance` to give the length a cable must EXCEED inside a zone to count as occupying it. The trench width is twice that distance, so a factor of 2 is exactly one width - a perpendicular crossing's own value; oblique crossings are longer, hence the default 3.5. Raise it where cables cross at very shallow angles. 0 disables the filter. |
| `ARES_CableReport_Round` | 2 | Decimal places for the soil-type length sums. |
| `ARES_CableReport_Excel_Visible` | False | Leave the workbook open/visible (True) vs silent (False). |

## Region Split
| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_RegionSplit_Keep_Original` | False | Keep the original region (True) vs delete it (False). |
| `ARES_RegionSplit_Collinear_Tol` | 0.000001 | Geometric epsilon; drives the cut-knife half-width. |
| `ARES_RegionSplit_Stroke_Tol` | 0.01 | Max chordal deviation when stroking curved boundaries. |
| `ARES_RegionMerge_Keep_Originals` | False | Keep both original regions (True) vs delete them (False). |

## Sheet Levels

Shows every level, in every open view, of the matching sheet models and their references (`ActivateSheetLevels` / `EditSheetLevelsOptions`). See [Sheet Levels](Sheet-Levels).

| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_Sheet_Levels_Model_Name` | `*Folio*` | Sheet-model name(s) whose levels are switched on. Case-insensitive, `*` / `?` wildcards, alternatives separated by `\|` (spaces around a separator are ignored; `[` / `]` are not supported). The pattern matches the whole name, so write `*Folio*` for "contains". Empty = nothing processed. |
| `ARES_Sheet_Levels_Attachments` | True | Also switch on the levels of everything a matching sheet references. False = the sheets' own levels only. |

## Custom properties
| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_Auto_Properties` | True | Master switch for auto-attaching custom properties to elements as they are created / modified. |
| `ARES_Property_Rules` | *(empty)* | Attach rules separated by `;`; each is `[@] condition [& condition…] = prop\|prop`, where a condition is `[!]Lvl[name]` / `Cell[name]` / `Type[type]` (`&` = AND, `!` = negation, `*`/`?` = wildcards, leading `@` = attach to the other group members). Example: `Type[Cell]&!Cell[ETIREF]=Repere ; @Cell[ETI0*]=Commune`. See [Custom Properties](Custom-Properties) for the full syntax. |

## Property Calculation

Value-calculation engine — fills property values per the calculation rules (`ARES_Calc_Rules`). See [Property Calculation](Property-Calculation).

| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_Property_Calc` | True | Master switch for the Property Calculation engine. |
| `ARES_Calc_Rules` | *(empty)* | Calculation rules separated by `;`; each is `Prop[name] [& condition…] = Source` (the `Prop[...]` wrapper is mandatory), where Source is a GROUP source read off a matching group cell or level — `GroupCellText[pattern]` (text) / `GroupCellCoord[pattern]` (coordinates) / `GroupCellId[pattern]` (ID) / `GroupCellLvl[pattern]` (level name) / `GroupCellColor[pattern]` (color) / `GroupCellStyle[pattern]` (line-style name) / `GroupCellWeight[pattern]` (line-weight) / `GroupLvlColor[pattern]` / `GroupLvlStyle[pattern]` / `GroupLvlWeight[pattern]` (same, but the matching member is found by its LEVEL name, any element type) / `GroupLength[n]` (length of the first linked geometry in the group) / `GroupColor` (color of the first LINKED element, no name/level to match, does NOT include the element itself) / `GroupProp[property]` (value of another property on the first LINKED element carrying it with a real value, does NOT include the element itself) — or a SELF source read off the element itself — `Value[text]` (fixed) / `Coord[n]` / `Id` / `Lvl` / `Color` / `Style` / `Weight` / `Length[n]`; a `pattern` may be several `\|`-separated alternatives. First matching rule per property wins (specific rules first). Example: `Prop[Repere]=GroupCellText[ETI*] ; Prop[XY]=Coord ; Prop[Coordonnee]=GroupCellCoord[ASUF*|SP0*] ; Prop[Longueur]=GroupLength[1]`. See [Property Calculation](Property-Calculation) for the full syntax. |
| `ARES_Calc_Detach_Empty` | False | When on, a property whose calculated value ends up empty is **detached** (via the tagger) instead of kept empty; a rule that still mandates it re-attaches it (empty). |
| `ARES_Length_Round` | 1 | Default number of decimals of the `Length` / `GroupLength` sources. Edited from the Property Calculation options panel. |

## Property Rendering

Displays a property's value inside a text: a `Prop[Name]` token is fully replaced by the value and kept up to date. See [Property Rendering](Property-Rendering).

| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_Text_Render` | True | Master switch for the Property Rendering engine. With it off, no text and no link is ever written. |
| `ARES_Update_ATLASCellLabel` | True | Rebuild the ATLAS label cell geometry after its text changes. Edited from the Property Rendering options panel. |
| `ARES_Cell_Is_Label_Name` | `ETI076\|ETI01E\|…` | Cell names treated as ATLAS labels (`\|` separated). Edited from the Property Rendering options panel. |

## Property Actuator

Writes a graphic attribute (Color, Level) FROM a custom property's value — the reverse of every other engine. See [Property Actuator](Property-Actuator).

| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_Actuate_Color` | False | Master switch: reflect the reserved `ARES_Color` property onto the element's own Color attribute. |
| `ARES_Actuate_Level` | False | Master switch: reflect the reserved `ARES_Lvl` property onto the element's own Level attribute. |

## Update & Language
| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_Update_Mute` | False | Silence the automatic startup update check. |
| `ARES_Update_Ignore_Version` | *(empty)* | Release the automatic check skips. |
| `ARES_Language` | *(empty)* | Forced UI language; empty = MicroStation `CONNECTUSER_LANGUAGE`. |

## General / automatic (no key-in)
| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_Round` | 2 | Default decimal rounding used by length computations. |
| `ARES_Bulk_Threshold` | 10 | Change events within the interval that trigger auto-suspend of change tracking. |
| `ARES_Bulk_Interval` | 1000 | Bulk-detection time window (ms). |
| `ARES_Direct_Processing` | True | Process each element change immediately instead of on the next idle. Set to `False` to fall back to the older deferred (queued) behaviour. |
| `ARES_Group_Split_Guard` | True | When a cut leaves two or more cable pieces in the same graphic group - breaking a cable at a point, for instance - and some element of that group carries a custom property, ARES asks what to do: **Yes** separates the group (each piece gets its own group, and every other element joins the nearest piece), **No** keeps everything as it is, **Cancel** undoes the cut (Escape and the close box do the same). Set to `False` to never ask. |
| `ARES_Form_Layout` | *(empty)* | Where each ARES panel was last left on screen. Written by ARES when you move a panel; not meant to be edited by hand. Clear it to bring every panel back to its default position. |
| `ARES_Theme_Current` | *(empty)* | The theme last loaded or saved from the theme window (`OpenARESThemes`), shown when it reopens. Written by ARES; `ImportARESConfig` clears it. Never part of a theme. See [System & Config](System-and-Config). |
