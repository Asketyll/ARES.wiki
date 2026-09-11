# Calcul de propriété

**Calcule** automatiquement la valeur d'une propriété personnalisée et l'écrit sur les éléments qui portent cette propriété — par exemple, tout le texte d'une **cellule étiquette** du groupe, les **coordonnées** de l'élément, ou une **valeur fixe**. Le Calcul de propriété est un moteur de valeur : il ne fait que remplir des valeurs, il **n'attache jamais** les propriétés lui-même (l'attache est le rôle des [Propriétés personnalisées](Proprietes-Personnalisees) — il n'écrit que là où la propriété est déjà attachée). Il réutilise les propriétés personnalisées (Item Types) du DGNLib **ARES** partagé.

## Fonctionnement — règles de calcul

La valeur de chaque propriété provient d'une **règle de calcul** dans `ARES_Calc_Rules`. Une règle s'écrit :

```
Prop[nom] [& condition]* = Source
```

- **`Prop[nom]`** — la propriété **cible** (un seul nom, pas de joker). ARES écrit la valeur de cette propriété partout où elle est attachée. **L'enveloppe `Prop[...]` est obligatoire** — `Prop[ARES_Color]=CellColor[TRIG*]`, jamais `ARES_Color=CellColor[TRIG*]` seul (facilement confondu avec la grammaire de condition des règles d'attache, dont le côté gauche n'a pas de `Prop[...]`).
- **`& condition`** *(optionnel)* — les mêmes conditions que les règles d'attache : `Lvl[niveau]`, `Cell[nom]`, `Type[type]`, combinées par `&` (ET), niées par `!`, avec les jokers `*` / `?` (voir [Propriétés personnalisées](Proprietes-Personnalisees)). La règle ne s'applique qu'aux éléments satisfaisant toutes les conditions.
- **`= Source`** — d'où vient la valeur. L'une de :

Il existe deux familles de source : une **source groupe** (`Cell*`, `Lvl*`, `GroupLength` et `GroupColor`) parcourt le groupe graphique de l'élément — lui-même inclus, sauf `GroupColor` (voir ci-dessous) — à la recherche d'un membre correspondant et lit la valeur sur ce membre ; une **source propre** lit l'attribut de l'élément lui-même.

| Source | Valeur |
|--------|--------|
| `CellText[motif]` | Tout le texte d'une cellule du groupe graphique de l'élément dont le nom correspond à `motif` (jokers autorisés ; `motif` peut lister plusieurs alternatives séparées par `\|`, ex. `ASUF*\|SP0*`). **Inclut l'élément lui-même** — une cellule étiquette qui porte la propriété reçoit son propre texte ; une cellule correspondante non groupée reçoit aussi son propre texte. |
| `CellCoord[motif]` | Les coordonnées `"X;Y"` de cette **même cellule correspondante** — la position de la cellule TAGUEUSE, pas celle de l'élément. Séparateur décimal toujours `.`. |
| `CellId[motif]` | L'identifiant de cette même cellule correspondante. |
| `CellLvl[motif]` | Le nom de niveau de cette même cellule correspondante. |
| `CellColor[motif]` | L'indice de couleur de cette même cellule correspondante. Si cette cellule est remplie en mode « contourné », c'est sa couleur de remplissage qui est lue plutôt que sa couleur de contour (sauf noir/blanc pur, qui gardent le contour) — voir `GroupColor` ci-dessous. |
| `CellStyle[motif]` | Le nom du style de trait de cette même cellule correspondante. |
| `CellWeight[motif]` | L'épaisseur de trait de cette même cellule correspondante. |
| `LvlColor[motif]` | L'indice de couleur du membre du groupe dont le **NIVEAU** correspond à `motif` (n'importe quel type d'élément, pas seulement une cellule — pour un groupe dont l'autorité est une ligne/un arc sur un niveau nommé, sans cellule nommée). Si la couleur de ce membre est en symbologie MicroStation « par niveau », c'est la couleur par défaut de ce niveau (bibliothèque de niveaux) qui est lue à la place ; la même résolution de couleur de remplissage que `CellColor`/`GroupColor` s'applique d'abord. |
| `LvlStyle[motif]` | Le nom du style de trait de ce même membre correspondant par niveau (le sien propre, sans résolution « par niveau »). |
| `LvlWeight[motif]` | L'épaisseur de trait de ce même membre correspondant par niveau — même résolution « par niveau » que `LvlColor`. |
| `GroupColor` | La couleur du PREMIER élément lié à celui-ci (aucun nom ni niveau à faire correspondre — juste le lien de groupe graphique, la même connexion que suivait la synchro couleur du [Rendu des propriétés](Rendu-des-Proprietes)). **Contrairement à toutes les autres sources ci-dessus, n'inclut PAS l'élément lui-même** — seul un AUTRE élément lié compte, pour qu'un texte puisse reprendre la couleur d'une ligne liée sans lire la sienne. Si cet élément lié est rempli en mode « contourné », `GroupColor` lit sa couleur de remplissage plutôt que sa couleur de contour — sauf si le remplissage est noir ou blanc pur, auquel cas il garde le contour. Si la couleur obtenue est en symbologie MicroStation « par niveau », c'est la couleur par défaut du niveau qui est lue, comme pour `LvlColor` ; une couleur « par cellule » ne donne rien plutôt qu'un indice inventé. Vide si l'élément n'est pas groupé ou n'a aucun élément lié. |
| `Value[texte]` | Une valeur littérale fixe (ex. `Value[Type-A]`). |
| `Coord` ou `Coord[n]` | Les coordonnées `"X;Y"` PROPRES de l'élément (`n` = nombre de décimales ; défaut = `ARES_Round`). Recalculées quand l'élément est déplacé. Séparateur décimal toujours `.` (jamais `,`, quelle que soit la langue du poste). |
| `Id` | L'identifiant PROPRE de l'élément. |
| `Lvl` | Le nom de niveau PROPRE de l'élément. |
| `Color` | L'indice de couleur PROPRE de l'élément. |
| `Style` | Le nom du style de trait PROPRE de l'élément. |
| `Weight` | L'épaisseur de trait PROPRE de l'élément. |
| `Length` ou `Length[n]` | La longueur géométrique PROPRE de l'élément (`n` = décimales ; défaut = `ARES_Length_Round`) — seulement si l'élément est lui-même une ligne/arc/forme/forme complexe/chaîne complexe ; vide sinon. |
| `GroupLength` ou `GroupLength[n]` | La longueur de la première ligne/arc/forme trouvée dans le groupe graphique de l'élément (lui-même inclus) — le cas courant : la propriété est sur un texte/une cellule, et la longueur vient de la géométrie liée. **C'est ce qui a remplacé les [Longueurs automatiques](Longueurs-Auto).** Si le groupe contient plusieurs géométries mesurables, la première trouvée impose la valeur et ARES le signale en barre d'état. |

Chaque source `Cell*`/`Lvl*` utilise la même grammaire de motif que `CellText` ; utilisez la famille `Cell*` quand une propriété doit porter un attribut de la cellule qui a groupé l'élément, et la famille `Lvl*` quand l'autorité du groupe est une géométrie simple sur un niveau nommé plutôt qu'une cellule nommée.

**Plusieurs règles pour la même propriété : la première qui correspond gagne.** Les règles sont essayées dans l'ordre, donc placez les règles **spécifiques** avant les générales. Exemple :

```
Prop[Repere]&Cell[ETIREF]=Value[REF] ; Prop[Repere]=CellText[ETI*] ; Prop[XY]=Coord ; Prop[Coordonnee]=CellCoord[ASUF*|SP0*] ; Prop[Longueur]=GroupLength[1]
```

Ici `Repere` vaut `REF` sur la cellule `ETIREF` (la première règle gagne), et le texte de la cellule `ETI*` du groupe ailleurs ; `XY` vaut les coordonnées propres de chaque élément ; `Coordonnee` vaut la position de la cellule `ASUF*`/`SP0*` qui a tagué le groupe ; `Longueur` vaut la longueur de la géométrie liée du groupe, arrondie à 1 décimale.

**La première règle qui correspond gagne, même si sa source ne trouve rien.** La correspondance porte sur les conditions de l'élément lui-même, pas sur le résultat : `Prop[ARES_Color]=LvlColor[*_Cana]` suivie de `Prop[ARES_Color]=LvlColor[*_Tronçon]` n'atteint jamais la seconde règle — sur un câble `*_Tronçon`, la première ne trouve aucun membre, la valeur est vidée, et c'est définitif. Pour accepter plusieurs niveaux, listez-les dans UN seul motif : `Prop[ARES_Color]=LvlColor[*_Cana|*_Tronçon]`.

Le moteur réagit en direct : il remplit une propriété quand elle est attachée, recalcule une source propre (`Coord`, `Length`, …) quand l'élément concerné change lui-même, suit un attribut d'une cellule ou d'un niveau correspondant (texte, coordonnées, niveau, couleur, style, épaisseur) quand il est modifié, suit la longueur de la géométrie liée pour `GroupLength`, et vide une valeur quand sa source disparaît (ou, avec `ARES_Calc_Detach_Empty` activé, détache la propriété). `CellId` n'a jamais besoin d'être recalculé après le remplissage initial — l'identifiant d'un élément ne change jamais.

## Édition des règles

La boîte d'options édite les règles de calcul **une à la fois**, exactement comme l'éditeur de règles d'attache des [Propriétés personnalisées](Proprietes-Personnalisees) : une liste déroulante éditable (choisir une règle → éditer → valider remplace ; saisie libre + valider ajoute ; vide + valider supprime), avec un **aperçu de syntaxe coloré** en dessous (mots-clefs en gras, `&` bleu, `!` orange, `*` / `?` vert, une combinaison de conditions impossible en rouge). Une règle mal formée est refusée (un message dans la barre d'état, rien n'est enregistré). Les éditions en masse passent toujours par l'import/export `.cfg`.

## Scinder une coordonnée en champs X/Y

`Coord`/`CellCoord` écrivent normalement une chaîne combinée `"X;Y"`. Si l'ItemType de la propriété cible possède exactement **2 champs `String` nommés `X` et `Y`** (à définir dans le dialogue Item Types — pas de VBA, pas de changement de règle), ARES le détecte automatiquement et écrit chaque coordonnée dans son propre champ au lieu de la chaîne combinée. Pour lire une seule coordonnée dans un texte rendu, utilise `Prop[Nom:X]` / `Prop[Nom:Y]` (voir [Rendu des propriétés](Rendu-des-Proprietes)). Une propriété à un seul champ continue d'écrire la chaîne combinée exactement comme avant — rien ne change tant que tu n'auteurs pas toi-même la forme à 2 champs.

Un champ de type `Point` natif de MicroStation n'est **pas** supporté — utilise 2 champs `String` séparés nommés `X`/`Y`.

## Sortie géographique (WGS84, EPSG, …)

`Coord`/`CellCoord` acceptent un second groupe optionnel entre crochets pour reprojeter la coordonnée vers un système géographique au lieu des coordonnées natives du DGN :

```
Prop[Coordonnee]=CellCoord[ASUE*|ASUF*|SP0*][LL84,6]
Prop[XY]=Coord[EPSG:4326,6]
```

Le groupe `[système,n]` accepte le nom du système et/ou le nombre de décimales, dans n'importe quel ordre, séparés par une virgule (`[LL84,6]` et `[6,LL84]` sont équivalents) ; chacun est optionnel indépendamment. Le résultat est formaté `"Latitude;Longitude"` — **pas** le même ordre de champs que les coordonnées natives (`"X;Y"`). Si `n` est omis, la sortie est en **pleine précision** (aucun arrondi), contrairement à `Coord[n]` natif qui a toujours un arrondi par défaut.

`système` est un nom réel du dictionnaire de systèmes de coordonnées géographiques de MicroStation — **le mot "WGS84" seul ne fonctionne pas** ; utilise `LL84` ou `EPSG:4326` pour WGS84. ARES n'énumère aucun système et ne vérifie pas le nom à l'avance : une règle avec un nom inconnu échoue à l'exécution (message en barre d'état), pas à la saisie.

ARES ne configure jamais lui-même de géoréférencement et ne déclenche jamais de dialogue MicroStation depuis ce mécanisme. Si le modèle actif n'a aucun géoréférencement configuré, la règle échoue proprement (aucune valeur, message en barre d'état) — configure le géoréférencement toi-même via la commande native MicroStation `GEOCOORDINATE SELECT LIBRARY`, puis modifie l'élément pour redéclencher le calcul.

## Commandes

### EditPropertyCalculationOptions

```
macro vba run [ARES]EditPropertyCalculationOptions
```

Ouvre les options du Calcul de propriété (l'interrupteur principal, l'option détacher-si-vide, et l'éditeur de règles de calcul). L'édition est en write-through — la config reste synchronisée, sans redémarrage.

## Variables de configuration

| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Property_Calc` | True | Interrupteur principal de la fonctionnalité. |
| `ARES_Calc_Rules` | *(vide)* | Les règles de calcul : `Prop[nom][&conditions]=Source ; …` (Source = `CellText\|CellCoord\|CellId\|CellLvl\|CellColor\|CellStyle\|CellWeight\|LvlColor\|LvlStyle\|LvlWeight[motif]` / `Value[texte]` / `Coord\|Length\|GroupLength[n]` / `Id\|Lvl\|Color\|Style\|Weight\|GroupColor` ; un `motif` peut lister plusieurs alternatives séparées par `\|`). La première règle qui correspond par propriété gagne. |
| `ARES_Calc_Detach_Empty` | False | Si active, une propriété dont la valeur calculée finit vide est **détachée** (le tagueur la retire) au lieu d'être conservée vide ; une règle qui l'impose encore la ré-attache (vide). |
