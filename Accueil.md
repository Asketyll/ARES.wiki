# ARES — Wiki

> 🇬🇧 [English version](Home)

**ARES** est un add-in de productivité pour MicroStation : longueurs automatiques, zonage, export de longueurs, découpe de région, et plus.

## Comment lancer une commande

Tapez un key-in dans le champ key-in de MicroStation :

```
macro vba run [ARES]NomDeCommande
```

## Commandes

| Page | Rôle |
|------|------|
| [Zonage](Zonage) | Génère des zones tampon autour des éléments. |
| [Export de zone](Export-de-Zone) | Exporte vers Excel les longueurs des éléments à l'intérieur des zones. |
| [Rapport de câbles](Rapport-de-Cables) | Une ligne Excel par câble : repères d'extrémité, nature, longueur, et longueur de tranchée par nature de sol. |
| [Découpe de région](Decoupe-de-Region) | Coupe une région fermée en deux d'un seul clic. |
| [Fusion de région](Fusion-de-Region) | Fusionne deux régions fermées en une seule en deux clics. |
| [Système & Config](Systeme-et-Config) | Mises à jour, langue, configuration, tests, documentation. |

## Référence

- [Variables de configuration](Variables-de-Configuration) — chaque variable ARES, sa valeur par défaut et son rôle.

---
*Langue : ARES suit `CONNECTUSER_LANGUAGE` de MicroStation par défaut ; vous pouvez la forcer — voir [Système & Config](Systeme-et-Config).*
