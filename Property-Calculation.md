# Property Calculation

Automatically **calculates** a custom property's value and writes it onto the elements that carry that property — for example, the full text of a group's **label cell**, the element's **coordinates**, or a **fixed value**. Property Calculation is a value engine: it only fills values in, it **never attaches** properties itself (attaching is [Custom Properties](Custom-Properties)' job — it writes only where the property is already attached). It reuses the shared **ARES** DGNLib custom properties (Item Types).

## How it works — calculation rules

Each property's value comes from a **calculation rule** in `ARES_Calc_Rules`. A rule is:

```
Prop[name] [& condition]* = Source
```

- **`Prop[name]`** — the **target** property (one name, no wildcards). ARES writes this property's value wherever it is attached.
- **`& condition`** *(optional)* — the same conditions as the attach rules: `Lvl[level]`, `Cell[name]`, `Type[type]`, combined with `&` (AND), negated with `!`, with `*` / `?` wildcards (see [Custom Properties](Custom-Properties)). The rule applies only to elements matching every condition.
- **`= Source`** — where the value comes from. One of:

| Source | Value |
|--------|-------|
| `CellText[pattern]` | The full text of a cell of the element's graphic group whose name matches `pattern` (wildcards allowed). **Includes the element itself** — a label cell that carries the property gets its own text; an ungrouped matching cell also gets its own text. |
| `Value[text]` | A fixed literal value (e.g. `Value[Type-A]`). |
| `Coord` or `Coord[n]` | The element's `"X;Y"` coordinates (`n` = number of decimals; default is `ARES_Round`). Recomputed when the element moves. |
| `Id` | The element's ID. |

**Several rules for the same property: the first that matches wins.** Rules are tried in order, so put the **specific** rules before the general ones. Example:

```
Prop[Repere]&Cell[ETIREF]=Value[REF] ; Prop[Repere]=CellText[ETI*] ; Prop[XY]=Coord
```

Here `Repere` is `REF` on the `ETIREF` cell (first rule wins), and the group's `ETI*` cell text elsewhere; `XY` is each element's coordinates. Separate rules with `;`.

The engine reacts live: filling a property when it is attached, recomputing `Coord` when an element moves, following a label cell's text when it is edited, and clearing a value when its source cell is deleted (or, with `ARES_Calc_Detach_Empty` on, detaching the property).

## Editing the rules

The options dialog edits the calc rules **one at a time**, exactly like the [Custom Properties](Custom-Properties) attach-rule editor: an editable drop-down (pick a rule → edit → commit replaces it; free-type + commit appends; empty + commit removes it), with a **coloured syntax preview** below it (keywords in bold, `&` blue, `!` orange, `*` / `?` green, an impossible-condition combination shown in red). A malformed rule is refused (a status-bar message, nothing saved). Bulk edits still travel via `.cfg` import/export.

## Commands

### EditPropertyCalculationOptions

```
macro vba run [ARES]EditPropertyCalculationOptions
```

Opens the Property Calculation options (the master switch, the detach-empty option, and the calc-rules editor). Editing is write-through — the config stays in sync, no restart.

## Configuration variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_Property_Calc` | False | Master switch for the feature (off by default). |
| `ARES_Calc_Rules` | *(empty)* | The calculation rules: `Prop[name][&conditions]=Source ; …` (Source = `CellText[pattern]` / `Value[text]` / `Coord[n]` / `Id`). First matching rule per property wins. |
| `ARES_Calc_Detach_Empty` | False | When on, a property whose calculated value ends up empty is **detached** (the tagger removes it) instead of being kept empty; a rule that still mandates the property re-attaches it (empty). |
