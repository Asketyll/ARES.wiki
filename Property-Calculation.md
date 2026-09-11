# Property Calculation

Automatically **calculates** a custom property's value and writes it onto the elements that carry that property — for example, the full text of a group's **label cell**, the element's **coordinates**, or a **fixed value**. Property Calculation is a value engine: it only fills values in, it **never attaches** properties itself (attaching is [Custom Properties](Custom-Properties)' job — it writes only where the property is already attached). It reuses the shared **ARES** DGNLib custom properties (Item Types).

## How it works — calculation rules

Each property's value comes from a **calculation rule** in `ARES_Calc_Rules`. A rule is:

```
Prop[name] [& condition]* = Source
```

- **`Prop[name]`** — the **target** property (one name, no wildcards). ARES writes this property's value wherever it is attached. **The `Prop[...]` wrapper is mandatory** — `Prop[ARES_Color]=CellColor[TRIG*]`, never the bare `ARES_Color=CellColor[TRIG*]` (easy to confuse with the attach-rule condition grammar, whose left side has no `Prop[...]`).
- **`& condition`** *(optional)* — the same conditions as the attach rules: `Lvl[level]`, `Cell[name]`, `Type[type]`, combined with `&` (AND), negated with `!`, with `*` / `?` wildcards (see [Custom Properties](Custom-Properties)). The rule applies only to elements matching every condition.
- **`= Source`** — where the value comes from. One of:

There are two families of source: a **group source** (`Cell*`, `Lvl*`, `GroupLength`, and `GroupColor`) scans the element's graphic group — including the element itself, except `GroupColor` (see below) — for a matching member and reads the value off that member; a **self source** reads the element's own attribute.

| Source | Value |
|--------|-------|
| `CellText[pattern]` | The full text of a cell of the element's graphic group whose name matches `pattern` (wildcards allowed; `pattern` may list several `\|`-separated alternatives, e.g. `ASUF*\|SP0*`). **Includes the element itself** — a label cell that carries the property gets its own text; an ungrouped matching cell also gets its own text. |
| `CellCoord[pattern]` | The `"X;Y"` coordinates of that **same matching cell** — the TAGGING cell's own position, not the element's. Decimal separator is always `.`. |
| `CellId[pattern]` | The ID of that same matching cell. |
| `CellLvl[pattern]` | The level name of that same matching cell. |
| `CellColor[pattern]` | The color index of that same matching cell. If that cell is filled and set to "outlined" fill mode, this reads its fill color instead of its outline color (except pure black/white, which keep the outline) — see `GroupColor` below. |
| `CellStyle[pattern]` | The line-style name of that same matching cell. |
| `CellWeight[pattern]` | The line-weight of that same matching cell. |
| `LvlColor[pattern]` | The color index of the group member whose **LEVEL** name matches `pattern` (any element type, not just a cell — for a group whose authority is a plain line/arc on a named level rather than a named cell). If that member's color is MicroStation's "ByLevel" symbology, this reads the level's own default color from the level library instead; the same fill-color resolution as `CellColor`/`GroupColor` applies first. |
| `LvlStyle[pattern]` | The line-style name of that same level-matching member (its own, no "ByLevel" resolution). |
| `LvlWeight[pattern]` | The line-weight of that same level-matching member — same "ByLevel" resolution as `LvlColor`. |
| `GroupColor` | The color of the FIRST element linked to this one (no name or level to match — just the graphic-group link, the same connection [Property Rendering](Property-Rendering)'s colour sync used to follow). **Unlike every other source above, does NOT include the element itself** — only an OTHER linked element counts, so a text can pick up a linked line's color without reading its own. If that linked element is filled with "outlined" fill mode, `GroupColor` reads its fill color instead of its outline color — unless the fill color is pure black or white, in which case it keeps the outline color. If the resulting color is MicroStation's "ByLevel" symbology, the level's own default color is read instead, same as `LvlColor`; a "ByCell" color yields nothing rather than a made-up index. Empty when the element is ungrouped or has no linked element. |
| `Value[text]` | A fixed literal value (e.g. `Value[Type-A]`). |
| `Coord` or `Coord[n]` | The element's OWN `"X;Y"` coordinates (`n` = number of decimals; default is `ARES_Round`). Recomputed when the element moves. Decimal separator is always `.` (never `,`, regardless of the station's language). |
| `Id` | The element's OWN ID. |
| `Lvl` | The element's OWN level name. |
| `Color` | The element's OWN color index. |
| `Style` | The element's OWN line-style name. |
| `Weight` | The element's OWN line-weight. |
| `Length` or `Length[n]` | The element's OWN geometry length (`n` = decimals; default is `ARES_Length_Round`) — only when the element itself is a Line/Arc/Shape/ComplexShape/ComplexString; empty otherwise. |
| `GroupLength` or `GroupLength[n]` | The length of the first line/arc/shape found in the element's graphic group (including itself) — the usual case: the property sits on a text/cell, and the length comes from the linked geometry. **This is what replaced [Auto Lengths](Auto-Lengths).** If the group holds several measurable geometries, the first one found sets the value and ARES says so on the status bar. |

Every `Cell*`/`Lvl*` source uses the same pattern grammar as `CellText`; use the `Cell*` family when a property must carry an attribute of the cell that grouped the element, and the `Lvl*` family when the group's authority is a plain geometry on a named level rather than a named cell.

**Several rules for the same property: the first that matches wins.** Rules are tried in order, so put the **specific** rules before the general ones. Example:

```
Prop[Repere]&Cell[ETIREF]=Value[REF] ; Prop[Repere]=CellText[ETI*] ; Prop[XY]=Coord ; Prop[Coordonnee]=CellCoord[ASUF*|SP0*] ; Prop[Longueur]=GroupLength[1]
```

Here `Repere` is `REF` on the `ETIREF` cell (first rule wins), and the group's `ETI*` cell text elsewhere; `XY` is each element's own coordinates; `Coordonnee` is the position of whichever `ASUF*`/`SP0*` cell tagged the group; `Longueur` is the length of the group's linked geometry, rounded to 1 decimal.

**The first rule that matches wins even when its source finds nothing.** Matching looks at the element's own conditions, not at the result: `Prop[ARES_Color]=LvlColor[*_Cana]` followed by `Prop[ARES_Color]=LvlColor[*_Tronçon]` never reaches the second rule — on a `*_Tronçon` cable the first one finds no member, the value is cleared, and that is final. To accept several levels, list them in ONE pattern: `Prop[ARES_Color]=LvlColor[*_Cana|*_Tronçon]`.

The engine reacts live: filling a property when it is attached, recomputing a self source (`Coord`, `Length`, …) when the relevant element itself changes, following a matching cell's or level's attribute (text, coordinates, level, color, style, weight) when it is edited, following the linked geometry's length for `GroupLength`, and clearing a value when its source disappears (or, with `ARES_Calc_Detach_Empty` on, detaching the property). `CellId` never needs to recompute after the initial fill — an element's ID cannot change.

## Editing the rules

The options dialog edits the calc rules **one at a time**, exactly like the [Custom Properties](Custom-Properties) attach-rule editor: an editable drop-down (pick a rule → edit → commit replaces it; free-type + commit appends; empty + commit removes it), with a **coloured syntax preview** below it (keywords in bold, `&` blue, `!` orange, `*` / `?` green, an impossible-condition combination shown in red). A malformed rule is refused (a status-bar message, nothing saved). Bulk edits still travel via `.cfg` import/export.

## Splitting a coordinate into X/Y fields

`Coord`/`CellCoord` normally write one combined `"X;Y"` string. If the target custom property's ItemType has exactly **2 `String` fields named `X` and `Y`** (set up in the Item Types dialog — no VBA, no rule change needed), ARES detects this automatically and writes each axis to its own field instead. Read a single axis in rendered text with `Prop[Name:X]` / `Prop[Name:Y]` (see [Property Rendering](Property-Rendering)). A property with a single field keeps writing the combined string exactly as before — nothing changes unless you author the 2-field shape yourself.

A native MicroStation `Point`-typed field is **not** supported — use 2 separate `String` fields named `X`/`Y`.

## Geographic output (WGS84, EPSG, …)

`Coord`/`CellCoord` accept a second, optional bracket group to reproject the coordinate to a geographic system instead of native DGN coordinates:

```
Prop[Coordonnee]=CellCoord[ASUE*|ASUF*|SP0*][LL84,6]
Prop[XY]=Coord[EPSG:4326,6]
```

The `[system,n]` group takes the system name and/or the decimal count, in either order, comma-separated (`[LL84,6]` and `[6,LL84]` are equivalent); each is independently optional. The result is formatted `"Latitude;Longitude"` — **not** the same field order as native coordinates (`"X;Y"`). If `n` is omitted, output is at **full precision** (no rounding), unlike native `Coord[n]`'s own always-rounded default.

`system` is a real name from MicroStation's own Geographic Coordinate System dictionary — **the bare word "WGS84" does not work**; use `LL84` or `EPSG:4326` for WGS84. ARES enumerates no systems and doesn't validate the name up front: a rule with an unrecognised name fails at run time (status-bar message), not at entry time.

ARES never configures georeferencing itself and never triggers a MicroStation dialog through this mechanism. If the active model has no georeferencing configured, the rule fails cleanly (no value, status-bar message) — configure georeferencing yourself via MicroStation's own `GEOCOORDINATE SELECT LIBRARY` command, then edit the element to retrigger the calculation.

## Commands

### EditPropertyCalculationOptions

```
macro vba run [ARES]EditPropertyCalculationOptions
```

Opens the Property Calculation options (the master switch, the detach-empty option, and the calc-rules editor). Editing is write-through — the config stays in sync, no restart.

## Configuration variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_Property_Calc` | True | Master switch for the feature. |
| `ARES_Calc_Rules` | *(empty)* | The calculation rules: `Prop[name][&conditions]=Source ; …` (Source = `CellText\|CellCoord\|CellId\|CellLvl\|CellColor\|CellStyle\|CellWeight\|LvlColor\|LvlStyle\|LvlWeight[pattern]` / `Value[text]` / `Coord\|Length\|GroupLength[n]` / `Id\|Lvl\|Color\|Style\|Weight\|GroupColor`; a `pattern` may be several `\|`-separated alternatives). First matching rule per property wins. |
| `ARES_Calc_Detach_Empty` | False | When on, a property whose calculated value ends up empty is **detached** (the tagger removes it) instead of being kept empty; a rule that still mandates the property re-attaches it (empty). |
