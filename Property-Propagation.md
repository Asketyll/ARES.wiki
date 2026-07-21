# Property Propagation

Automatically propagates a **trigger "label cell"**'s full text as the value of a chosen custom property onto **every other element of the cell's graphic group** (cells or not). Opt-in and **off by default**. It reuses the shared **ARES** DGNLib custom properties (Item Types) — ARES only attaches / reads / writes them (the definitions are authored via MicroStation's Item Types dialog).

## Commands

### EditPropagationOptions

```
macro vba run [ARES]EditPropagationOptions
```

Opens the Property Propagation options dialog — master switch, the list of trigger cell names, and the target property (the variables below). Editing is write-through (config stays in sync, no restart). The property picker lists the members of `ARES_Custom_Property_List` and is enabled only while the master switch is on.

## Behavior

- **Add / modify** a trigger cell → ARES reads **all** the text it contains (sub-`TextElement`s, `TextNodeElement` lines, nested cells), joins the fragments with a single space, and writes the result as the target property's value on **every other member** of the cell's graphic group. Members that already hold that value are left untouched (no redundant writes).
- **Modify** the cell's text → the members' values update; emptying the text clears them (members that never had the property are not newly tagged).
- **Delete** the trigger cell → the property is **detached** from its former group members — **unless another trigger cell still governs the group**, in which case the surviving cell's current text is re-propagated instead of detaching.
- **Several trigger cells in one group** → they all write the same property; the **last-modified one imposes its value**, and a one-shot status warns you. A single trigger cell per group is recommended.

## Configuration variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_Property_Propagation` | False | Master switch for the feature (off by default). |
| `ARES_Propagation_Cells` | *(empty)* | `\|`-separated names of the cells that trigger propagation (matched on the cell name, case-insensitive). Empty = dormant. Example: `ETI076\|ETI01E`. |
| `ARES_Propagation_Property` | *(empty)* | Target custom property that receives the cell's text — must be a member of `ARES_Custom_Property_List`. Empty = nothing is written. |

## Guidelines

- **Target a free-text (String) property** — one without a value list / picklist — so any cell text is accepted. A constrained (picklist) property rejects off-list text: the write is skipped and a status warns you.
- In the "ARES" DGNLib, the ItemType's **internal property name should match the ItemType name exactly** — e.g. an ItemType `Repere` whose internal property is named `Repére :` (accent + colon) will otherwise reject the write. ARES tolerates a differing name (a fallback resolves it), but keeping them identical is the recommended convention.
- **One trigger cell per graphic group** is recommended; several cells all write the same property (last-modified wins) and raise a warning.
- **Shared cells are not supported** (normal cells only), and the feature acts on the **active model** only.
