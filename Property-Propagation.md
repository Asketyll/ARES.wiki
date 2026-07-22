# Property Propagation

Automatically writes a **trigger "label cell"**'s full text as the **value** of the custom properties that cell's tagging rules target, onto the **other elements of the cell's graphic group** — but only where the property has **already been attached** by a rule. Property Propagation is a value calculator: it fills values in, it never attaches properties itself. Both the **trigger cells and their target properties come from the `@CellName=prop` rules** in [Custom Properties](Custom-Properties) (`ARES_Property_Rules`) — the single source; there is no separate cell or property list here. Opt-in and **off by default**. It reuses the shared **ARES** DGNLib custom properties (Item Types) — ARES only attaches (through the rules) / reads / writes them.

## Commands

### EditPropagationOptions

```
macro vba run [ARES]EditPropagationOptions
```

Opens the Property Propagation options (the variables below). Editing is write-through — the config stays in sync, no restart.

## Behavior

- **The rules are the single source.** A `@CellName=prop` rule does double duty: it **attaches** `prop` to the other members of a graphic group containing a cell named `CellName`, AND it makes that cell a **trigger** whose text is written into `prop`. Property Propagation only fills in the **value**; attach is the rules' job.
- **Add / modify** a trigger cell → ARES reads **all** its text (sub-`TextElement`s, `TextNodeElement` lines, nested cells), joins the fragments with a single space, and writes the result into **each property its rules target**, on **each other group member that already carries that property**. A rule `@X=P1|P2` fills **both** `P1` and `P2`; two `@X=…` rules for the same cell add their properties together. When the rule attaches and targets in the same pass, the member is attached (by the rule) and valued (by propagation) in a **single pass**. Members already holding the value are left untouched.
- **No member carries the property** → nothing is written, and a one-shot status reminds you to **add an attach rule first** (in [Custom Properties](Custom-Properties)).
- **Modify** the cell's text → the members' values update; **emptying** the text clears them.
- **Delete** the trigger cell, or empty its text, with **no other trigger cell** targeting that property → the members' values are **cleared** and the property stays attached. If the option **"Remove emptied properties after calculation"** (`ARES_Propagation_Detach_Empty`, off by default) is on, the property is instead **detached** — a detached member is re-tagged only when a **new trigger cell is added / modified** in its group. With **another trigger cell targeting the same property still present**, its current text is re-propagated instead (neither cleared nor detached).
- **Several trigger cells targeting the same property in one group** → the **last-modified one imposes its value** for that property, and a one-shot status warns you. Cells targeting **different** properties don't conflict — each fills its own. One trigger cell per property is recommended.

## Configuration variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_Property_Propagation` | False | Master switch for the feature (off by default). |
| `ARES_Propagation_Detach_Empty` | False | When on, a value emptied by the calculation (cell deleted / text cleared, no surviving trigger cell for that property) causes the property to be **detached** (the tagger removes it) instead of just cleared. A rule that still mandates the property re-attaches it (empty). |

The **trigger cells and target properties are not configured here** — they come from the `@CellName=prop` rules in [Custom Properties](Custom-Properties) (`ARES_Property_Rules`).

## Guidelines

- **Attach the property first.** Propagation writes only into a property that a [Custom Properties](Custom-Properties) rule has already attached — a level rule (`WALLS=Commune`) or a cell-group rule (`@ETI076=Commune`). Without a matching attach rule nothing is written, and a status reminds you to add one.
- **Do not declare the same property in both a level rule and an `@CellName` rule.** With the detach-empty option on, the level rule would re-attach the property right after a detach (the rules always win), causing avoidable churn. Pick one attach path per property.
- **Target a free-text (String) property** — one without a value list / picklist — so any cell text is accepted. A constrained (picklist) property rejects off-list text: the write is skipped and a status warns you.
- In the "ARES" DGNLib, keep the ItemType's **internal property name identical to the ItemType name** (ARES tolerates a differing name via a fallback, but identical is the recommended convention).
- **One trigger cell per property** is recommended; several cells targeting the same property (last-modified wins) raise a warning, while cells targeting different properties coexist cleanly.
- **Shared cells are not supported** (normal cells only), and the feature acts on the **active model** only.
