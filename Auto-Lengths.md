# Auto Lengths — removed

**Auto Lengths no longer exists.** It has been replaced by [Property Calculation](Property-Calculation) (which computes the length) and [Property Rendering](Property-Rendering) (which writes it into the text).

The result on the drawing is identical, character for character: a text that used to read `BTA T70 (12,3m)` still reads `BTA T70 (12,3m)`. Only the way you set it up has changed.

## What happens to my existing texts?

**Nothing — and that is the point to understand.** A text still written in the old format keeps exactly the text it had the day Auto Lengths was removed. It is simply **frozen**: it no longer updates when you stretch or replace the linked geometry.

Nothing is destroyed, nothing is rewritten behind your back. There is no automatic conversion, deliberately: your drawings are converted by hand, at your own pace.

## How do I convert a text?

Three steps, per text.

**1. Attach the property.** The text must carry a custom property that will hold the length — see [Custom Properties](Custom-Properties).

**2. Add a calculation rule** so that property is filled with the length of the geometry in the same graphic group (`ARES_Calc_Rules`):

```
Prop[Longueur]=GroupLength[1]
```

`[1]` is the number of decimals. Full syntax on [Property Calculation](Property-Calculation).

**3. Replace the trigger with a token in the text.** Where you used to type the trigger, type the property name between `Prop[` and `]`:

| Before | After |
|--------|-------|
| `BTA T70 (Xx_m)` | `BTA T70 (Prop[Longueur]m)` |

Then link the text (automatic if the property is already attached, otherwise `macro vba run [ARES]BindPropertyRender`) — see [Property Rendering](Property-Rendering).

## Behaviours that did not come across

- **The text colour is no longer set at the same time as the length.** A converted text keeps its own colour. Colour synchronisation with the linked geometry still exists on its own, now via the Property Actuator's `GroupColor` calculation source (see [Property Actuator](Property-Actuator)) rather than the retired `ARES_Only_Color_Update` hook — and still works for a text linked to a geometry. On a group holding a single geometry, the result is what it always was.
- **When a graphic group holds several measurable geometries**, Auto Lengths used to ask you which one to use. `GroupLength` takes the **first one found** and tells you on the status bar that the group is ambiguous. If that matters for a given group, put the length property on a text grouped with the single geometry you mean.
- **In that same multi-member case, colour and length no longer follow the same element.** The length comes from the first *measurable geometry*; the colour comes from the first *linked element of any kind* — which may be another text or a cell. The two used to be the same element by construction, since Auto Lengths painted with the colour of the geometry it had just measured. One more reason to keep a label grouped with the single geometry it describes.

## What happened to the variables

| Variable | Fate |
|----------|------|
| `ARES_Auto_Lengths` | **removed** |
| `ARES_Update_Lengths` | **removed** |
| `ARES_Update_Color_With_Length` | **removed** (see above) |
| `ARES_Length_Triggers` | **removed** (2026-09-10) — kept for a while so you could look up the pattern your site used while converting; the code that read it is gone too |
| `ARES_Length_Trigger_ID` | **removed** (2026-09-10) — same reason |
| `ARES_Length_Round` | **removed** (2026-09-30) — it had survived as the default decimals of the `Length` / `GroupLength` calculation sources; those sources now state their own decimals, so a rule reads the same on every station. See [Property Calculation](Property-Calculation). |
| `ARES_Only_Color_Update` | **removed** (2026-08-24) — its colour-sync role is superseded by the Property Actuator's `GroupColor` calculation source, see [Property Actuator](Property-Actuator) |
| `ARES_Update_ATLASCellLabel` | **kept and active** — editable from the Property Rendering options panel |
| `ARES_Cell_Is_Label_Name` | **kept and active** — editable from the Property Rendering options panel |

Full list: [Configuration Variables](Configuration-Variables).

The two key-ins `ForceUpdateLength` and `EditAutoLengthsOptions` no longer exist.
