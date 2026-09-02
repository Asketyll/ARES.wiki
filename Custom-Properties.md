# Custom Properties

Automatically attaches DGNLib-defined custom properties (Item Types) to elements as they are created or modified, driven by configurable rules. The property definitions and their value lists live in the shared **ARES** DGNLib (authored via MicroStation's Item Types dialog); ARES only attaches / reads / writes them. Rules attach a property using **conditions** on an element's level, name and type (see below). This is the single place where properties get attached — the [Property Calculation](Property-Calculation) engine fills their values per its own calculation rules, [Property Rendering](Property-Rendering) displays those values inside a text, and [Property Actuator](Property-Actuator) can reflect a value back onto the element's own Color/Level.

The ARES installer declares the library for you: it appends one line to your user configuration file so that `MS_DGNLIBLIST` covers `C:\ARES\Rsc`. At startup ARES only *checks* that the declaration is there — it never writes that variable itself, which would override your site's own configuration — and logs what to repair if it is missing. It then brings the ARES libraries into each file you open, so the properties are available there without any manual step.
You do not have to declare the library yourself. At startup ARES checks that its DGNLib is listed in `MS_DGNLIBLIST` and adds it if it is missing — appending to the list, never replacing it, so the libraries your site already declares are untouched. It then brings the ARES libraries into each file you open, so the properties are available there without any manual step.

## Commands

### EditPropertyTaggingOptions

```
macro vba run [ARES]EditPropertyTaggingOptions
```

Opens the custom-property options dialog — master switch, property list, and tagging rules (the variables below). Editing is write-through (config stays in sync, no restart); a rule change applies live on the next created / modified element.

### OpenPropertyLibrary

```
macro vba run [ARES]OpenPropertyLibrary
```

Opens the DGNLib holding the ARES custom-property definitions (`ARES_Custom_Properties.dgnlib`, located via `MS_DGNLIBLIST`) and raises the Item Types dialog on it, so ItemTypes and their value lists can be edited straight away. MicroStation closes the working file to do so; when you re-open your working file afterwards, ARES refreshes the Item Type state automatically — the edits show up without restarting.

## Rule syntax

`ARES_Property_Rules` is a list of rules **separated by `;`**. Each rule is:

```
[@] condition [& condition …] = prop|prop…
```

The properties on the right of `=` are **separated by `|`** and must be ItemTypes authored in the "ARES" DGNLib (open it with [`OpenPropertyLibrary`](#openpropertylibrary)) — the library itself is the list of available properties.

### Conditions

A **condition** is `Keyword[name|name|…]`, optionally negated with a leading `!`. Three keywords (case-insensitive):

- **`Lvl[name]`** — the element's MicroStation level. Example: `Lvl[WALLS]`.
- **`Cell[name]`** — a cell with that name (implies the element is a cell). Example: `Cell[ETI076]`.
- **`Type[name]`** — the element type (`Line`, `Arc`, `Shape`, `Text`, …); `Type[Cell]` matches **any** cell. Example: `Type[Line]`.

Inside the brackets, **several names are separated by `|`** (a match on any of them) and **everything is literal except `|`** — so `=`, `&` and spaces are part of the name (`Lvl[Poste=HTA]`, `Lvl[R&D]` are valid). `;`, `[` and `]` are not allowed inside the brackets.

- **`&` = AND** — `Cell[X]&Lvl[Y]=P` matches a cell named `X` **and** on level `Y`. For OR, write **several rules**.
- **`!` = strict negation** — `!Cell[A]` means "is **not** a cell named A"; a line (not a cell) satisfies it. So "a cell, but not the one named A" is `Type[Cell]&!Cell[A]=Repere`.
- **`*` / `?` = wildcards** in `Lvl`/`Cell` names (`*` any run, `?` one character): `@Cell[ETI0*]=Repere` targets any cell whose name starts with `ETI0`. (Not used in `Type`.)

### The `@` modifier

A leading **`@`** makes the rule attach to the **other members of the matching element's graphic group** (not the element itself, and nothing without a real group). Without `@`, the property attaches to the matching element itself. "Itself **and** its group" = two rules: `Cell[X]=P ; @Cell[X]=P`.

**An element added to an existing group is served too:** when you add an element to a graphic group that is already tagged, it receives the `@` rule's properties at its next processing — you do **not** need to move or re-edit the matching element (the cell, for instance) to trigger it. Note the deliberate asymmetry: removing an element from the group does **not** remove its properties.

### Example

```
Type[Cell]&!Cell[ETIREF]=Repere ; @Cell[ETI0*]=Commune ; Lvl[ARES_Tranchee]=Coupe_Type
```

- `Type[Cell]&!Cell[ETIREF]=Repere` → attaches `Repere` to any cell **except** the one named `ETIREF`.
- `@Cell[ETI0*]=Commune` → attaches `Commune` to the **other** group members of any cell whose name starts with `ETI0`.
- `Lvl[ARES_Tranchee]=Coupe_Type` → attaches `Coupe_Type` to every element on level `ARES_Tranchee`.

> **Separator trap:** `;` separates **rules**; `|` separates **names inside `[...]`** and **properties after `=`**. Don't swap them.

### Editing the rules

In the options dialog the rules are edited **one at a time** through an editable drop-down: pick a rule to load it, edit and commit to replace it, type a new one to add it, or clear it to remove it. On commit the rule is **validated and normalised** — a malformed rule (unknown keyword, a wildcard in `Type`, a property joined with `|` where a `;` was meant, …) is **refused** with a `PropertyRuleInvalid` status; a valid rule is stored in a **compact canonical form**. Below the box, a **coloured preview** shows the structure: `@` pink, `&` dark blue, `!` orange, wildcards green, and any **contradictory condition in red**. (Bulk edits travel via `.cfg` import/export — see [System & Config](System-and-Config).)

> **Old (v1) format removed.** The previous `level[:type]=prop` / `@CellName=prop` syntax is **no longer valid** — such a rule is refused by the editor and ignored by the engine. Rewrite it with the conditions above: `WALLS=Commune` → `Lvl[WALLS]=Commune`, `@ETI076=Commune` → `@Cell[ETI076]=Commune`.

### Guidelines

- **Prefer narrow conditions.** A bare negation like `!Cell[A]=P` matches almost everything, making ARES process many elements — scope it with a positive condition (`Type[Cell]&!Cell[A]=P`).
- **A rule that can never match** — e.g. `Cell[X]&Type[Line]` (a cell is not a line) or `!Type[Cell]&Cell[X]` (forbids a cell while requiring one) — is flagged **red** in the preview; fix or remove it.
- **Don't attach the same property from two competing rules** (a `Lvl` rule and an `@` rule targeting the same property) — pick one attach path per property.

## Configuration variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_Auto_Properties` | True | Master switch for auto-attaching custom properties to elements as they are created / modified. |
| `ARES_Property_Rules` | *(empty)* | Attach rules **separated by `;`**; each is `[@] condition [& condition…] = prop\|prop`, where a condition is `[!]Lvl[name]` / `Cell[name]` / `Type[type]` (`&` = AND, `!` = negation, `*`/`?` = wildcards, leading `@` = attach to the other group members). Example: `Type[Cell]&!Cell[ETIREF]=Repere ; @Cell[ETI0*]=Commune`. See the full syntax above. |
