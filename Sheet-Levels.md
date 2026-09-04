# Sheet Levels

Turns the **global display** on for every level of every **sheet model** of the active design file whose name matches a pattern — by default, every model whose name contains `Folio`. Nothing else about the levels is touched: frozen levels stay frozen, per-view display is left alone, and no model is opened or made active.

## Command

### ActivateSheetLevels

```
macro vba run [ARES]ActivateSheetLevels
```

Goes through the models of the active design file, keeps the **sheet** models whose name matches `ARES_Sheet_Levels_Model_Name`, and switches every one of their levels to displayed. Design and drawing models are skipped whatever their name, and the active model is never changed. The status bar reports how many sheet models were processed and how many levels were actually switched on. If at least one level moved, the open views are refreshed so the change is visible straight away.

A level that is **frozen**, or switched off in the sheet's own **view**, stays invisible — those are two other switches, and this command does not touch them. What it turns on is **Global Display**, the level's own on/off in the Level Manager.

An empty pattern does nothing at all — it is never read as "every model" — and says so on the status bar; a value made only of `\|` separators and spaces counts as empty. A sheet model that is read-only (its file, or the model itself, is locked) is skipped and reported, never written.

## Configuration variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_Sheet_Levels_Model_Name` | `*Folio*` | Sheet-model name(s) whose levels get displayed. Case-insensitive, `*` and `?` wildcards, several alternatives separated by `\|` (spaces around a separator are ignored). The pattern matches the WHOLE name, so `Folio` alone would only match a model named exactly `Folio` — write `*Folio*` for "contains". `[` and `]` are not supported in a pattern. Empty = nothing is processed. |
