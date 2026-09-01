# Rapport de câbles

Produit une ligne Excel par câble : ses repères d'extrémité (Repere), sa nature et sa longueur totale (propriétés personnalisées lues sur les éléments groupés avec lui), et sa longueur de tranchée répartie par nature de sol — une colonne par valeur distincte, additionnée quand plusieurs zones le long du même câble partagent la même valeur. Exemple :

| Repère | Nature | Longueur | CH2C | TRIC |
|--------|--------|----------|------|------|
| RAS 1 - D3UP 1 | HTAS 3x150 AL | 493,6 | 293,6 | 200 |

**Ce qu'ARES recherche**

- **Câbles** : tout élément du ou des niveaux de câbles — Line, Arc, LineString, Shape, ComplexString ou ComplexShape.
- **Repère** : la cellule la plus proche, dans le rayon de recherche, de chaque extrémité du câble et portant la propriété Repère, écrite `début - fin` (dans le sens de tracé du câble). Une Shape/ComplexShape fermée n'a pas d'extrémités : pas de repère (ses longueurs sont quand même rapportées).
- **Nature / Longueur** : lues telles quelles sur l'élément groupé avec le câble (groupe graphique) qui porte la propriété — un texte, une cellule, n'importe quel membre ; les deux peuvent être sur des membres différents.
- **Colonnes par nature de sol** : pour chaque zone de tranchée (Shape/ComplexShape sur le niveau des zones, par ex. produite par `RunOutline` et découpée avec `SplitRegion`), la longueur du câble à l'intérieur de la zone s'ajoute à la colonne portant la valeur de la propriété nature de sol de cette zone. Colonnes triées par ordre alphabétique ; une case sans contribution reste vide. Une zone sans valeur de nature de sol ne contribue à rien.

Un repère, une nature ou une longueur manquants sont un trou attendu dans le dessin : la case reste vide et la ligne est comptée *incomplète* dans la ligne de statut finale — rien n'est journalisé.

## Commandes

### EditCableReportOptions

```
macro vba run [ARES]EditCableReportOptions
```

Ouvre la boîte d'options du Rapport de câbles (configure les variables ci-dessous). Les quatre champs de nom de propriété listent les ItemTypes créés dans le DGNLib « ARES ».

### ExportCableReport

```
macro vba run [ARES]ExportCableReport
```

Lance le rapport et demande où enregistrer le `.xlsx` (annuler interrompt). Ligne de statut : `N câble(s), N colonne(s) de nature de sol, N incomplet(s)`.

## Variables de configuration

| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_CableReport_Cable_Level` | *(vide)* | **Obligatoire.** Niveau(x) des câbles, séparés par `\|`. Les niveaux inexistants sont ignorés (signalés dans la barre de statut) ; si aucun n'existe, le rapport s'arrête. |
| `ARES_CableReport_Zone_Level` | *(vide)* | Niveau des zones de tranchée. Vide = `ARES_Outline_Output_Level`. Aucune zone trouvée → le rapport tourne quand même, sans colonnes de nature de sol. |
| `ARES_CableReport_Repere_Property` | Repere | Propriété personnalisée lue sur chaque cellule d'extrémité. |
| `ARES_CableReport_Nature_Property` | Nature | Propriété personnalisée lue sur le groupe du câble pour sa nature/type. |
| `ARES_CableReport_Longueur_Property` | Longueur | Propriété personnalisée lue sur le groupe du câble pour sa longueur totale. |
| `ARES_CableReport_Zone_Property` | Coupe_Type | Propriété personnalisée lue sur chaque zone ; une colonne par valeur distincte. |
| `ARES_CableReport_Search_Radius` | 2.0 | Rayon de recherche (unités maître) autour de chaque extrémité de câble pour la cellule Repère. |
| `ARES_CableReport_Round` | 2 | Nombre de décimales des sommes de longueur par nature de sol. |
| `ARES_CableReport_Excel_Visible` | False | True = laisse le classeur ouvert dans Excel après l'export ; False = silencieux (classeur fermé, Excel quitté s'il a été lancé par ARES). |

Chaque nom de propriété doit être un ItemType du DGNLib « ARES » ; un nom invalide est signalé et la colonne correspondante reste vide.
