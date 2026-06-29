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
| [Longueurs automatiques](Longueurs-Auto) | Écrit la longueur d'une géométrie liée dans un déclencheur texte (+ synchro couleur). |
| [Zonage](Zonage) | Génère des zones tampon autour des éléments. |
| [Export de zone](Export-de-Zone) | Exporte vers Excel les longueurs des éléments à l'intérieur des zones. |
| [Découpe de région](Decoupe-de-Region) | Coupe une région fermée en deux d'un seul clic. |
| [Système & Config](Systeme-et-Config) | Mises à jour, langue, configuration, tests, documentation. |

## Référence

- [Variables de configuration](Variables-de-Configuration) — chaque variable ARES, sa valeur par défaut et son rôle.

---
*Langue : ARES suit `CONNECTUSER_LANGUAGE` de MicroStation par défaut ; vous pouvez la forcer — voir [Système & Config](Systeme-et-Config).*
