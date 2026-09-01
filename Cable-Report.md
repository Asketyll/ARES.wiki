# Cable Report

Builds one Excel row per cable: its end markers (Repere), its nature and total length (custom properties read off the elements grouped with it), and its trenching length broken down by soil type — one column per distinct soil-type value, summed when several zones along the same cable share a value. Example:

| Repere | Nature | Length | CH2C | TRIC |
|--------|--------|--------|------|------|
| RAS 1 - D3UP 1 | HTAS 3x150 AL | 493.6 | 293.6 | 200 |

**What ARES looks for**

- **Cables**: every element on the cable level(s) — Line, Arc, LineString, Shape, ComplexString or ComplexShape.
- **Repere**: the nearest cell within the search radius of each end of the cable that carries the Repere property, written `start - end` (in the cable's own drawing direction). A closed Shape/ComplexShape has no ends, so no Repere (its lengths are still reported).
- **Nature / Length**: read, as-is, off whichever element grouped with the cable (graphic group) carries the property — a text, a cell, any member; the two may sit on different members.
- **Soil-type columns**: for each trenching zone (Shape/ComplexShape on the zone level, e.g. produced by `RunOutline` and cut with `SplitRegion`), the cable's length inside that zone is added to the column named after the zone's soil-type property value. Columns are sorted alphabetically; a cell with nothing to add stays blank. A zone with no soil-type value contributes nothing.

A missing Repere, Nature or Length is an expected gap in the drawing: the cell is left blank and the row is counted as *incomplete* in the final status line — nothing is logged.

## Commands

### EditCableReportOptions

```
macro vba run [ARES]EditCableReportOptions
```

Opens the Cable Report options dialog (configures the variables below). The four property-name fields list the ItemTypes authored in the "ARES" DGNLib.

### ExportCableReport

```
macro vba run [ARES]ExportCableReport
```

Runs the report and prompts for where to save the `.xlsx` (cancelling aborts). Status line: `N cable(s), N soil-type column(s), N incomplete`.

## Configuration variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_CableReport_Cable_Level` | *(empty)* | **Required.** Level(s) holding the cables, pipe-separated (`\|`). Non-existent names are ignored (reported on the status bar); if none exists the report aborts. |
| `ARES_CableReport_Zone_Level` | *(empty)* | Level holding the trenching zones. Empty = `ARES_Outline_Output_Level`. No zones found → the report still runs, with no soil-type columns. |
| `ARES_CableReport_Repere_Property` | Repere | Custom property read off each end cell. |
| `ARES_CableReport_Nature_Property` | Nature | Custom property read off the cable's group for its nature/type. |
| `ARES_CableReport_Longueur_Property` | Longueur | Custom property read off the cable's group for its total length. |
| `ARES_CableReport_Zone_Property` | Coupe_Type | Custom property read off each zone; one column per distinct value. |
| `ARES_CableReport_Search_Radius` | 2.0 | Search radius (master units) around each cable end for the Repere cell. |
| `ARES_CableReport_Round` | 2 | Decimal places for the soil-type length sums. |
| `ARES_CableReport_Excel_Visible` | False | True = leave the workbook open in Excel after export; False = silent (workbook closed, Excel quit if ARES started it). |

Each property name must be an ItemType of the "ARES" DGNLib; an invalid name is reported and that column is left blank.
