# Propriétés personnalisées

Attache automatiquement des propriétés personnalisées définies dans le DGNLib (Item Types) aux éléments à leur création ou modification, selon des règles configurables. Les définitions et leurs listes de valeurs vivent dans le DGNLib **ARES** partagé (créées via la boîte Item Types de MicroStation) ; ARES ne fait que les attacher / lire / écrire. Les règles attachent une propriété à l'aide de **conditions** sur le niveau, le nom et le type d'un élément (voir ci-dessous). C'est le seul endroit où les propriétés sont attachées — le moteur de [Calcul de propriété](Calcul-de-Propriete) en remplit les valeurs selon ses propres règles de calcul, le [Rendu des propriétés](Rendu-des-Proprietes) affiche ces valeurs à l'intérieur d'un texte, et l'[Actionneur de propriété](Actionneur-de-Propriete) peut refléter une valeur sur la Couleur/le Niveau propre de l'élément.

L'installeur ARES déclare la bibliothèque pour vous : il ajoute une ligne à votre fichier de configuration utilisateur pour que `MS_DGNLIBLIST` couvre `C:\ARES\Rsc`. Au démarrage, ARES se contente de *vérifier* que la déclaration est présente — il n'écrit jamais cette variable lui-même, ce qui écraserait la configuration propre à votre site — et journalise la réparation à faire si elle manque. Il attache ensuite les bibliothèques ARES à chaque fichier que vous ouvrez, pour que les propriétés y soient disponibles sans manipulation.
Vous n'avez pas à déclarer la bibliothèque vous-même. Au démarrage, ARES vérifie que son DGNLib figure dans `MS_DGNLIBLIST` et l'ajoute s'il en est absent — en s'ajoutant à la liste, jamais en la remplaçant, de sorte que les bibliothèques déjà déclarées par votre site restent intactes. Il attache ensuite les bibliothèques ARES à chaque fichier que vous ouvrez, pour que les propriétés y soient disponibles sans manipulation.

## Commandes

### EditPropertyTaggingOptions

```
macro vba run [ARES]EditPropertyTaggingOptions
```

Ouvre la boîte d'options des propriétés personnalisées — interrupteur principal, liste des propriétés et règles d'attache (les variables ci-dessous). L'édition est en write-through (la config reste synchronisée, sans redémarrage) ; une modification de règle s'applique à chaud au prochain élément créé / modifié.

### OpenPropertyLibrary

```
macro vba run [ARES]OpenPropertyLibrary
```

Ouvre le DGNLib contenant les définitions des propriétés personnalisées ARES (`ARES_Custom_Properties.dgnlib`, localisé via `MS_DGNLIBLIST`) et affiche la boîte Item Types dessus, pour éditer directement les ItemTypes et leurs listes de valeurs. MicroStation ferme le fichier de travail pour ce faire ; à sa réouverture, ARES rafraîchit automatiquement l'état des Item Types — les modifications apparaissent sans redémarrage.

## Syntaxe des règles

`ARES_Property_Rules` est une liste de règles **séparées par `;`**. Chaque règle s'écrit :

```
[@] condition [& condition …] = prop|prop…
```

Les propriétés à droite du `=` sont **séparées par `|`** et doivent être des ItemTypes créés dans le DGNLib « ARES » (ouvrez-le avec [`OpenPropertyLibrary`](#openpropertylibrary)) — la bibliothèque elle-même est la liste des propriétés disponibles.

### Conditions

Une **condition** est `MotClé[nom|nom|…]`, éventuellement niée par un `!` en tête. Trois mots-clés (insensibles à la casse) :

- **`Lvl[nom]`** — le niveau MicroStation de l'élément. Exemple : `Lvl[WALLS]`.
- **`Cell[nom]`** — une cellule portant ce nom (implique que l'élément est une cellule). Exemple : `Cell[ETI076]`.
- **`Type[nom]`** — le type d'élément (`Line`, `Arc`, `Shape`, `Text`, …) ; `Type[Cell]` correspond à **toute** cellule. Exemple : `Type[Line]`.

Dans les crochets, **plusieurs noms se séparent par `|`** (correspondance sur l'un d'eux) et **tout est littéral sauf `|`** — donc `=`, `&` et les espaces font partie du nom (`Lvl[Poste=HTA]`, `Lvl[R&D]` sont valides). `;`, `[` et `]` sont interdits dans les crochets.

- **`&` = ET** — `Cell[X]&Lvl[Y]=P` correspond à une cellule nommée `X` **et** sur le niveau `Y`. Pour un OU, écrivez **plusieurs règles**.
- **`!` = négation stricte** — `!Cell[A]` signifie « n'est **pas** une cellule nommée A » ; une ligne (qui n'est pas une cellule) le satisfait. Donc « une cellule, mais pas celle nommée A » s'écrit `Type[Cell]&!Cell[A]=Repere`.
- **`*` / `?` = jokers** dans les noms `Lvl`/`Cell` (`*` une suite quelconque, `?` un caractère) : `@Cell[ETI0*]=Repere` vise toute cellule dont le nom commence par `ETI0`. (Non utilisés dans `Type`.)

### Le modificateur `@`

Un **`@`** en tête fait que la règle attache aux **autres membres du groupe graphique de l'élément correspondant** (pas l'élément lui-même, et rien sans groupe réel). Sans `@`, la propriété s'attache à l'élément correspondant lui-même. « Soi-même **et** son groupe » = deux règles : `Cell[X]=P ; @Cell[X]=P`.

**Un élément ajouté à un groupe existant est servi aussi :** quand vous ajoutez un élément à un groupe graphique déjà étiqueté, il reçoit les propriétés de la règle `@` à son prochain traitement — inutile de déplacer ou de rééditer l'élément correspondant (la cellule, par exemple) pour le déclencher. Noter l'asymétrie volontaire : retirer un élément du groupe ne lui **retire pas** ses propriétés.

### Exemple

```
Type[Cell]&!Cell[ETIREF]=Repere ; @Cell[ETI0*]=Commune ; Lvl[ARES_Tranchee]=Coupe_Type
```

- `Type[Cell]&!Cell[ETIREF]=Repere` → attache `Repere` à toute cellule **sauf** celle nommée `ETIREF`.
- `@Cell[ETI0*]=Commune` → attache `Commune` aux **autres** membres du groupe de toute cellule dont le nom commence par `ETI0`.
- `Lvl[ARES_Tranchee]=Coupe_Type` → attache `Coupe_Type` à chaque élément du niveau `ARES_Tranchee`.

> **Piège des séparateurs :** `;` sépare les **règles** ; `|` sépare les **noms dans `[...]`** et les **propriétés après `=`**. Ne les intervertissez pas.

### Édition des règles

Dans la boîte d'options, les règles s'éditent **une par une** via une liste déroulante modifiable : choisissez une règle pour la charger, éditez-la et validez pour la remplacer, saisissez-en une nouvelle pour l'ajouter, ou videz-la pour la supprimer. À la validation, la règle est **contrôlée et normalisée** — une règle malformée (mot-clé inconnu, un joker dans `Type`, des propriétés jointes par `|` là où un `;` était attendu, …) est **refusée** avec le statut `PropertyRuleInvalid` ; une règle valide est stockée sous une **forme canonique compacte**. Sous le champ, un **aperçu coloré** montre la structure : `@` rose, `&` bleu foncé, `!` orange, jokers en vert, et toute **condition contradictoire en rouge**. (Les éditions en masse passent par l'import/export `.cfg` — voir [Système & Config](Systeme-et-Config).)

> **Ancien format (v1) supprimé.** L'ancienne syntaxe `niveau[:type]=prop` / `@NomCellule=prop` **n'est plus valide** — une telle règle est refusée par l'éditeur et ignorée par le moteur. Réécrivez-la avec les conditions ci-dessus : `WALLS=Commune` → `Lvl[WALLS]=Commune`, `@ETI076=Commune` → `@Cell[ETI076]=Commune`.

### Recommandations

- **Préférez des conditions étroites.** Une négation seule comme `!Cell[A]=P` correspond à presque tout, ce qui fait traiter beaucoup d'éléments à ARES — encadrez-la d'une condition positive (`Type[Cell]&!Cell[A]=P`).
- **Une règle qui ne peut jamais correspondre** — p. ex. `Cell[X]&Type[Line]` (une cellule n'est pas une ligne) ou `!Type[Cell]&Cell[X]` (interdit une cellule tout en en exigeant une) — est signalée en **rouge** dans l'aperçu ; corrigez-la ou supprimez-la.
- **N'attachez pas la même propriété depuis deux règles concurrentes** (une règle `Lvl` et une règle `@` visant la même propriété) — choisissez une seule voie d'attache par propriété.

## Variables de configuration

| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Auto_Properties` | True | Interrupteur principal de l'attache automatique des propriétés personnalisées à la création / modification des éléments. |
| `ARES_Property_Rules` | *(vide)* | Règles d'attache **séparées par `;`** ; chacune s'écrit `[@] condition [& condition…] = prop\|prop`, où une condition est `[!]Lvl[nom]` / `Cell[nom]` / `Type[type]` (`&` = ET, `!` = négation, `*`/`?` = jokers, `@` en tête = attache aux autres membres du groupe). Exemple : `Type[Cell]&!Cell[ETIREF]=Repere ; @Cell[ETI0*]=Commune`. Voir la syntaxe complète ci-dessus. |
