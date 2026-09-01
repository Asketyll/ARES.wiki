# ARES — Wiki

> 🇫🇷 [Version française](Accueil)

**ARES** is a MicroStation productivity add-in: automatic lengths, zoning, length export, region split, and more.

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
| [System & Config](System-and-Config) | Updates, language, configuration, tests, documentation. |

## Reference

- [Configuration Variables](Configuration-Variables) — every ARES variable, its default and purpose.

---
*Language: ARES follows MicroStation's `CONNECTUSER_LANGUAGE` by default; you can override it — see [System & Config](System-and-Config).*
