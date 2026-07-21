# Propagation de propriété

Propage automatiquement tout le texte d'une **cellule étiquette déclencheuse** comme valeur d'une propriété personnalisée choisie sur **chaque autre élément du groupe graphique de la cellule** (cellules ou non). Optionnelle et **désactivée par défaut**. Elle réutilise les propriétés personnalisées (Item Types) du DGNLib **ARES** partagé — ARES ne fait que les attacher / lire / écrire (les définitions sont créées via la boîte Item Types de MicroStation).

## Commandes

### EditPropagationOptions

```
macro vba run [ARES]EditPropagationOptions
```

Ouvre la boîte d'options de la Propagation de propriété — interrupteur principal, liste des noms de cellules déclencheuses et propriété cible (les variables ci-dessous). L'édition est en write-through (la config reste synchronisée, sans redémarrage). Le sélecteur de propriété liste les membres de `ARES_Custom_Property_List` et n'est actif que lorsque l'interrupteur principal est activé.

## Comportement

- **Ajout / modification** d'une cellule déclencheuse → ARES lit **tout** le texte qu'elle contient (sous-`TextElement`, lignes de `TextNodeElement`, cellules imbriquées), joint les fragments par un espace, et écrit le résultat comme valeur de la propriété cible sur **chaque autre membre** du groupe graphique de la cellule. Les membres portant déjà cette valeur ne sont pas réécrits.
- **Modification** du texte de la cellule → les valeurs des membres sont mises à jour ; vider le texte les efface (les membres n'ayant jamais porté la propriété ne sont pas nouvellement étiquetés).
- **Suppression** de la cellule déclencheuse → la propriété est **détachée** de ses anciens membres de groupe — **sauf si une autre cellule déclencheuse régit encore le groupe**, auquel cas le texte courant de la cellule survivante est re-propagé au lieu d'un détachement.
- **Plusieurs cellules déclencheuses dans un même groupe** → elles écrivent toutes la même propriété ; la **dernière modifiée impose sa valeur**, et un statut ponctuel vous en avertit. Une seule cellule déclencheuse par groupe est recommandée.

## Variables de configuration

| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Property_Propagation` | False | Interrupteur principal de la fonctionnalité (désactivée par défaut). |
| `ARES_Propagation_Cells` | *(vide)* | Noms `\|`-séparés des cellules qui déclenchent la propagation (comparés au nom de la cellule, insensible à la casse). Vide = inactive. Exemple : `ETI076\|ETI01E`. |
| `ARES_Propagation_Property` | *(vide)* | Propriété personnalisée cible qui reçoit le texte de la cellule — doit être un membre de `ARES_Custom_Property_List`. Vide = rien n'est écrit. |

## Recommandations

- **Visez une propriété en texte libre (String)** — sans liste de valeurs / picklist — afin que n'importe quel texte de cellule soit accepté. Une propriété contrainte (picklist) refuse un texte hors liste : l'écriture est ignorée et un statut vous en avertit.
- Dans le DGNLib « ARES », le **nom interne de la propriété de l'ItemType doit être exactement identique au nom de l'ItemType** — par exemple un ItemType `Repere` dont la propriété interne s'appelle `Repére :` (accent + deux-points) refuserait sinon l'écriture. ARES tolère un nom différent (un repli le résout), mais garder les deux identiques reste la convention recommandée.
- **Une seule cellule déclencheuse par groupe graphique** est recommandée ; plusieurs cellules écrivent toutes la même propriété (la dernière modifiée gagne) et déclenchent un avertissement.
- **Les cellules partagées ne sont pas prises en charge** (cellules normales uniquement), et la fonctionnalité n'agit que sur le **modèle actif**.
