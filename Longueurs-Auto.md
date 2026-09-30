# Longueurs automatiques — retiré

**Les Longueurs automatiques n'existent plus.** Elles sont remplacées par le [Calcul de propriété](Calcul-de-Propriete) (qui calcule la longueur) et le [Rendu des propriétés](Rendu-des-Proprietes) (qui l'écrit dans le texte).

Le résultat sur le dessin est identique, caractère pour caractère : un texte qui affichait `BTA T70 (12,3m)` affiche toujours `BTA T70 (12,3m)`. Seule la façon de le mettre en place change.

## Que deviennent mes textes existants ?

**Rien — et c'est le point à comprendre.** Un texte encore écrit à l'ancien format conserve exactement le texte qu'il avait le jour du retrait. Il est simplement **figé** : il ne se met plus à jour quand vous étirez ou remplacez la géométrie liée.

Rien n'est détruit, rien n'est réécrit à votre insu. Il n'y a **aucune conversion automatique**, volontairement : vos dessins se convertissent à la main, à votre rythme.

## Comment convertir un texte ?

Trois étapes, par texte.

**1. Attacher la propriété.** Le texte doit porter une propriété personnalisée qui contiendra la longueur — voir [Propriétés personnalisées](Proprietes-Personnalisees).

**2. Ajouter une règle de calcul** pour que cette propriété soit remplie avec la longueur de la géométrie du même groupe graphique (`ARES_Calc_Rules`) :

```
Prop[Longueur]=GroupLength[1]
```

`[1]` est le nombre de décimales. Syntaxe complète sur [Calcul de propriété](Calcul-de-Propriete).

**3. Remplacer le déclencheur par un token dans le texte.** Là où vous tapiez le déclencheur, tapez le nom de la propriété entre `Prop[` et `]` :

| Avant | Après |
|-------|-------|
| `BTA T70 (Xx_m)` | `BTA T70 (Prop[Longueur]m)` |

Puis liez le texte (automatique si la propriété est déjà attachée, sinon `macro vba run [ARES]BindPropertyRender`) — voir [Rendu des propriétés](Rendu-des-Proprietes).

## Comportements qui n'ont pas été repris

- **La couleur du texte n'est plus écrite en même temps que la longueur.** Un texte converti garde sa propre couleur. La synchronisation de couleur avec la géométrie liée existe toujours de son côté, désormais via la source de calcul `GroupColor` de l'Actionneur de propriété (voir [Actionneur de propriété](Actionneur-de-Propriete)) plutôt que via le mécanisme retiré `ARES_Only_Color_Update` — et fonctionne toujours pour un texte lié à une géométrie. Sur un groupe ne contenant qu'une seule géométrie, le résultat est celui d'avant.
- **Quand un groupe graphique contient plusieurs géométries mesurables**, les Longueurs automatiques vous demandaient laquelle utiliser. `GroupLength` prend la **première trouvée** et vous signale en barre d'état que le groupe est ambigu. Si cela compte pour un groupe donné, placez la propriété de longueur sur un texte groupé avec la seule géométrie visée.
- **Dans ce même cas à plusieurs membres, la couleur et la longueur ne suivent plus le même élément.** La longueur vient de la première *géométrie mesurable* ; la couleur vient du premier *élément lié, quel qu'il soit* — qui peut être un autre texte ou une cellule. Les deux désignaient auparavant le même élément par construction, puisque les Longueurs automatiques peignaient avec la couleur de la géométrie qu'elles venaient de mesurer. Une raison de plus de garder une étiquette groupée avec la seule géométrie qu'elle décrit.

## Ce que deviennent les variables

| Variable | Sort |
|----------|------|
| `ARES_Auto_Lengths` | **supprimée** |
| `ARES_Update_Lengths` | **supprimée** |
| `ARES_Update_Color_With_Length` | **supprimée** (voir ci-dessus) |
| `ARES_Length_Triggers` | **supprimée** (2026-09-10) — conservée un temps pour que vous puissiez retrouver le motif utilisé par votre site pendant la conversion ; le code qui la lisait a disparu aussi |
| `ARES_Length_Trigger_ID` | **supprimée** (2026-09-10) — même raison |
| `ARES_Length_Round` | **supprimée** (2026-09-30) — elle avait survécu comme nombre de décimales par défaut des sources de calcul `Length` / `GroupLength` ; ces sources indiquent désormais leur propre arrondi, de sorte qu'une règle se lit de la même façon sur tous les postes. Voir [Calcul de propriété](Calcul-de-Propriete). |
| `ARES_Only_Color_Update` | **supprimée** (2026-08-24) — son rôle de synchro couleur est repris par la source de calcul `GroupColor` de l'Actionneur de propriété, voir [Actionneur de propriété](Actionneur-de-Propriete) |
| `ARES_Update_ATLASCellLabel` | **conservée et active** — modifiable depuis le panneau d'options du Rendu des propriétés |
| `ARES_Cell_Is_Label_Name` | **conservée et active** — modifiable depuis le panneau d'options du Rendu des propriétés |

Liste complète : [Variables de configuration](Variables-de-Configuration).

Les deux key-ins `ForceUpdateLength` et `EditAutoLengthsOptions` n'existent plus.
