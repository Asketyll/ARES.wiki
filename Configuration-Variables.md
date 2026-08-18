# Configuration Variables

Every ARES variable is a **MicroStation configuration variable**. Set them in MicroStation's configuration, or via the feature options dialogs and the [System & Config](System-and-Config) commands.

## Auto Lengths
| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_Auto_Lengths` | True | Master switch for automatic length insertion. |
| `ARES_Update_Lengths` | True | Recompute the length when the linked geometry changes. |
| `ARES_Length_Triggers` | `(Xx_m)` | Trigger pattern(s); several separated by `\|`. |
| `ARES_Length_Trigger_ID` | `Xx_` | Placeholder replaced by the value; must be in every trigger. |
| `ARES_Length_Round` | 1 | Decimal places for the inserted length. |
| `ARES_Update_Color_With_Length` | True | Sync the text color to the linked geometry. |
| `ARES_Only_Color_Update` | True | Color-only mode (no length change). |
| `ARES_Update_ATLASCellLabel` | True | Rebuild ATLAS label cell geometry after a text edit. |
| `ARES_Cell_Is_Label_Name` | `ETI076\|ETI01E\|…` | Cell names treated as ATLAS labels (`\|` separated). |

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

## Region Split
| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_RegionSplit_Keep_Original` | False | Keep the original region (True) vs delete it (False). |
| `ARES_RegionSplit_Collinear_Tol` | 0.000001 | Geometric epsilon; drives the cut-knife half-width. |
| `ARES_RegionSplit_Stroke_Tol` | 0.01 | Max chordal deviation when stroking curved boundaries. |

## Custom properties
| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_Auto_Properties` | True | Master switch for auto-attaching custom properties to elements as they are created / modified. |
| `ARES_Property_Rules` | *(empty)* | Attach rules separated by `;`; each is `[@] condition [& condition…] = prop\|prop`, where a condition is `[!]Lvl[name]` / `Cell[name]` / `Type[type]` (`&` = AND, `!` = negation, `*`/`?` = wildcards, leading `@` = attach to the other group members). Example: `Type[Cell]&!Cell[ETIREF]=Repere ; @Cell[ETI0*]=Commune`. See [Custom Properties](Custom-Properties) for the full syntax. |

## Property Calculation

Value-calculation engine — fills property values per the calculation rules (`ARES_Calc_Rules`). See [Property Calculation](Property-Calculation).

| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_Property_Calc` | False | Master switch for the Property Calculation engine (off by default). |
| `ARES_Calc_Rules` | *(empty)* | Calculation rules separated by `;`; each is `Prop[name] [& condition…] = Source`, where Source is a GROUP source read off a matching group cell — `CellText[pattern]` (text) / `CellCoord[pattern]` (coordinates) / `CellId[pattern]` (ID) / `CellLvl[pattern]` (level name) / `CellColor[pattern]` (color) / `CellStyle[pattern]` (line-style name) / `CellWeight[pattern]` (line-weight) / `GroupLength[n]` (length of the first linked geometry in the group) — or a SELF source read off the element itself — `Value[text]` (fixed) / `Coord[n]` / `Id` / `Lvl` / `Color` / `Style` / `Weight` / `Length[n]`; a `pattern` may be several `\|`-separated alternatives. First matching rule per property wins (specific rules first). Example: `Prop[Repere]=CellText[ETI*] ; Prop[XY]=Coord ; Prop[Coordonnee]=CellCoord[ASUF*|SP0*] ; Prop[Longueur]=GroupLength[1]`. See [Property Calculation](Property-Calculation) for the full syntax. |
| `ARES_Calc_Detach_Empty` | False | When on, a property whose calculated value ends up empty is **detached** (via the tagger) instead of kept empty; a rule that still mandates it re-attaches it (empty). |

## Property Rendering

Displays a property's value inside a text: a `Prop[Name]` token is fully replaced by the value and kept up to date. See [Property Rendering](Property-Rendering).

| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_Text_Render` | False | Master switch for the Property Rendering engine (off by default). With it off, no text and no link is ever written. |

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
| `ARES_Unit_testing` | *(sample)* | Sample variable exercised by the test suite. |
