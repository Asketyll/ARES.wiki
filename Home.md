# ARES — Wiki

> 🇫🇷 [Version française](Accueil)

**ARES** is a MicroStation productivity add-in: custom properties that fill and display themselves, zoning, length export to Excel, region editing, and more.

## How to run a command

Type a key-in in MicroStation's key-in field:

```
macro vba run [ARES]CommandName
```

## Commands

| Page | What it does |
|------|--------------|
| [Zoning](Zoning) | Generate buffer zones around elements. |
| [Zone Export](Zone-Export) | Export element lengths inside zones to Excel. |
| [Cable Report](Cable-Report) | One Excel row per cable: end markers, nature, length, and trenching length per soil type. |
| [Region Split](Region-Split) | Split a closed region into two with a single click. |
| [Region Merge](Region-Merge) | Fuse two closed regions into one with two clicks. |
| [Sheet Levels](Sheet-Levels) | Show every level of every sheet model matching a pattern (default `*Folio*`), references included. |
| [System & Config](System-and-Config) | Updates, language, configuration, tests, documentation. |

## Property system

These four engines run on their own as you draw — no key-in to launch, one options dialog each.

| Page | What it does |
|------|--------------|
| [Custom Properties](Custom-Properties) | Attach properties to elements as they are created or modified. |
| [Property Calculation](Property-Calculation) | Fill those properties with a value computed from the drawing. |
| [Property Rendering](Property-Rendering) | Display a property value inside a text: type `Prop[Name]`. |
| [Property Actuator](Property-Actuator) | Reflect a property value onto the element's own colour or level. |

## Reference

- [Configuration Variables](Configuration-Variables) — every ARES variable, its default and purpose.

---
*Language: ARES follows MicroStation's `CONNECTUSER_LANGUAGE` by default; you can override it — see [System & Config](System-and-Config).*
