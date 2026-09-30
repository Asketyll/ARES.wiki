# System & Config

Update checks, language, variable & configuration management, tests, and documentation.

## Update

### CheckForUpdate

```
macro vba run [ARES]CheckForUpdate
```

Manually checks GitHub for a newer ARES release; bypasses the mute / ignore-version preferences (which only affect the automatic startup check).

Accepting an update closes MicroStation: the files are replaced once it has released them, then a dialog reports the run line by line — what was downloaded, what landed where, and the verdict. Every file is checked against the release's own SHA-256 after download and again once in place, so a partial install is reported as such and offered again next time instead of being recorded as done. The same lines accumulate in `C:\ARES\ARES_update.log`.

| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_Update_Mute` | False | When True, silences the automatic startup update check. |
| `ARES_Update_Ignore_Version` | *(empty)* | A specific release the automatic check skips. |

## Language

Forces the ARES interface language. Restart afterwards.

```
macro vba run [ARES]English
```

```
macro vba run [ARES]Français
```

| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_Language` | *(empty)* | Language read by ARES. When empty, ARES falls back to MicroStation's `CONNECTUSER_LANGUAGE`. |

## Window positions

The option dialogs remember where you last placed them on screen — across MicroStation restarts and on multi-monitor setups. To forget every saved position and re-center any dialog currently open:

```
macro vba run [ARES]ResetFormPositions
```

| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_Form_Layout` | *(empty)* | Internal — each dialog's last position (percent of the virtual desktop). Managed automatically; not meant to be edited by hand. |

## Recalculation

Forces ARES to fully re-evaluate the selected element(s) — Property Tagging, Property Calculation, Property Actuator and Property Rendering, then propagates to linked elements exactly as a normal edit would. Use this when a change doesn't seem to have propagated instantly — for example, editing a custom-property value directly through MicroStation's native Properties dialog can occasionally not take full effect right away on linked elements:

```
macro vba run [ARES]RecalculateSelection
```

Select the element(s) first; an empty selection is reported on the status bar.

## Variable management

Reset all ARES variables to their default values:

```
macro vba run [ARES]ResetARESVariables
```

Remove all ARES variables:

```
macro vba run [ARES]RemoveARESVariables
```

## Configuration files

Export the current configuration to a file. The save dialog opens in `C:\ARES\Thème` (created if needed), so an export is also listed as a theme:

```
macro vba run [ARES]ExportARESConfig
```

Import a configuration from a file. It applies at once, open option dialogs included:

```
macro vba run [ARES]ImportARESConfig
```

Display a summary of the current configuration:

```
macro vba run [ARES]ShowARESConfigSummary
```

## Configuration themes

A theme is a named set of business settings — tagging and calculation rules, levels, export and report options — kept as a `.cfg` file in `C:\ARES\Thème`. Open the theme window:

```
macro vba run [ARES]OpenARESThemes
```

Picking a theme in the list loads it at once: its settings replace the current ones and govern the next modified element, with no restart; a setting the file does not name keeps its value. **Save** (or Enter in the name box) saves the current settings under the typed name, and asks before overwriting an existing theme. The language, the window positions, the update choices and the change-tracking settings are never loaded from a theme nor saved into one. Delete or rename a theme in Windows Explorer.

| Variable | Default | Purpose |
|----------|---------|---------|
| `ARES_Theme_Current` | *(empty)* | The theme last loaded or saved from the theme window, shown when it reopens. Managed automatically; `ImportARESConfig` clears it. |

## Testing

> ⚠️ **Deprecated / unmaintained** — these commands are no longer kept up to date and may not reflect the current code.

Run all ARES unit tests:

```
macro vba run [ARES]RunARESTests
```

Run the ARES performance tests:

```
macro vba run [ARES]RunARESPerformanceTests
```

## Diagnostics

Write ARES's most recent internal call-stack trace to the log file, on demand — useful when reporting a bug, to show which ARES modules ran through a given edit:

```
macro vba run [ARES]LogCallStack
```

Every logged error also automatically includes the call-stack chain that led to it, so this is only needed to capture normal (non-error) processing for troubleshooting.

## Documentation

Open this wiki in your default browser, in your ARES language:

```
macro vba run [ARES]OpenARESWiki
```

➡️ See [Configuration Variables](Configuration-Variables) for the full list of every ARES variable.
