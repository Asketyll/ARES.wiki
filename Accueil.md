# ARES — Wiki

> 🇬🇧 [English version](Home)

**ARES** est un add-in de productivité pour MicroStation : des propriétés personnalisées qui se remplissent et s'affichent toutes seules, du zonage, de l'export de longueurs vers Excel, de l'édition de régions, et plus encore.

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
| [Niveaux des modèles papier](Niveaux-des-Modeles-Papier) | Affiche tous les niveaux de chaque modèle papier correspondant à un motif (par défaut `*Folio*`), références comprises. |
| [Système & Config](Systeme-et-Config) | Mises à jour, langue, configuration, tests, documentation. |

## Système de propriétés

Ces quatre moteurs tournent tout seuls pendant que vous dessinez — aucun key-in à lancer, un panneau d'options chacun.

| Page | Rôle |
|------|------|
| [Propriétés personnalisées](Proprietes-Personnalisees) | Attache les propriétés aux éléments à leur création ou modification. |
| [Calcul de propriété](Calcul-de-Propriete) | Remplit ces propriétés avec une valeur calculée depuis le dessin. |
| [Rendu des propriétés](Rendu-des-Proprietes) | Affiche la valeur d'une propriété dans un texte : tapez `Prop[Nom]`. |
| [Actionneur de propriété](Actionneur-de-Propriete) | Répercute la valeur d'une propriété sur la couleur ou le niveau de l'élément. |

## Référence

- [Variables de configuration](Variables-de-Configuration) — chaque variable ARES, sa valeur par défaut et son rôle.

---
*Langue : ARES suit `CONNECTUSER_LANGUAGE` de MicroStation par défaut ; vous pouvez la forcer — voir [Système & Config](Systeme-et-Config).*
