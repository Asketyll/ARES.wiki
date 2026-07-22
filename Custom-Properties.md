# Custom Properties

Automatically attaches DGNLib-defined custom properties (Item Types) to elements as they are created or modified, driven by configurable rules. The property definitions and their value lists live in the shared **ARES** DGNLib (authored via MicroStation's Item Types dialog); ARES only attaches / reads / writes them. Rules attach a property **by level**, **by level + element type**, or **by cell group** (`@CellName`). This is the single place where properties get attached — [Property Propagation](Property-Propagation) only fills their values.

## Commands

### EditPropertyTaggingOptions

```
macro vba run [ARES]EditPropertyTaggingOptions
```

Opens the custom-property options dialog — master switch, property list, and tagging rules (the variables below). Editing is write-through (config stays in sync, no restart); a rule change applies live on the next created / modified element.

## Rule syntax

`ARES_Property_Rules` is a list of rules **separated by `;`**. Each rule is `selector=prop|prop|…`, where the properties on the right of `=` are **separated by `|`** and must be members of `ARES_Custom_Property_List`. A selector is one of:

- **`level`** — attaches to every element on that MicroStation level (case-insensitive). Example: `WALLS=Commune`.
- **`level:type`** — restricts to a single element type. Example: `DOORS:Cell=Commune`.
- **`@CellName`** — a **cell-group** rule: attaches to the **other members of the graphic group** of any cell named `CellName` (the named cell itself is not tagged). Example: `@ETI076=Commune`.

Real example — one level rule and two cell-group rules:

```
ARES_Tranchee=Coupe_Type;@ETI03Z=Repere;@ETI053B=Repere
```

- `ARES_Tranchee=Coupe_Type` → attaches `Coupe_Type` to every element on level `ARES_Tranchee`.
- `@ETI03Z=Repere` and `@ETI053B=Repere` → attach `Repere` to the group members of any cell named `ETI03Z` / `ETI053B`.

> **Separator trap:** `;` separates **rules**, `|` separates **properties inside one rule**. `WALLS=Commune|Coupe_Type` is *one* rule attaching two properties; `WALLS=Commune;DOORS=Coupe_Type` is *two* rules. Don't swap them.

**Editing the rules.** In the options dialog the rules are edited **one at a time** through an editable drop-down: pick a rule to load it, edit it and commit to replace it, type a new one to add it, or clear it to remove it. Each commit is **validated** — a malformed rule (for example properties joined with `|` where a `;` was meant) is **refused** with a `PropertyRuleInvalid` status instead of being silently ignored. A raw text editor for the whole `;`-joined string is still available for pasting or reviewing a full config, and it is validated the same way.

A cell-group rule pairs naturally with [Property Propagation](Property-Propagation): the `@CellName` rule attaches the property to the group, and Property Propagation fills its value from the cell's text — attach and value in a single pass.

## Configuration variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_Custom_Property_List` | `Commune\|Coupe_Type` | `\|`-separated names of the ARES custom properties (each name is both the ItemType and the property in the "ARES" DGNLib). Add your own after authoring the matching ItemType + value list in the DGNLib. |
| `ARES_Auto_Properties` | True | Master switch for auto-attaching custom properties to elements as they are created / modified. |
| `ARES_Property_Rules` | *(empty)* | Attach rules, **separated by `;`**; each is `selector=prop\|prop`. Selector = `level`, `level:type`, or `@CellName` (attaches to the members of a graphic group containing a cell named CellName). Example: `ARES_Tranchee=Coupe_Type ; @ETI076=Commune`. |
