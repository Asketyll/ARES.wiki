# Propagation de propriété

Écrit automatiquement tout le texte d'une **cellule étiquette déclencheuse** comme **valeur** des propriétés personnalisées visées par les règles de cette cellule, sur les **autres éléments du groupe graphique de la cellule** — mais uniquement là où la propriété a **déjà été attachée** par une règle. La Propagation de propriété est un calculateur de valeur : elle remplit des valeurs, elle n'attache jamais les propriétés elle-même. Les **cellules déclencheuses et leurs propriétés cibles proviennent toutes des règles `@NomCellule=prop`** des [Propriétés personnalisées](Proprietes-Personnalisees) (`ARES_Property_Rules`) — la source unique ; il n'y a plus de liste de cellules ou de propriétés ici. Optionnelle et **désactivée par défaut**. Elle réutilise les propriétés personnalisées (Item Types) du DGNLib **ARES** partagé — ARES ne fait que les attacher (via les règles) / lire / écrire.

## Commandes

### EditPropagationOptions

```
macro vba run [ARES]EditPropagationOptions
```

Ouvre les options de la Propagation de propriété (les variables ci-dessous). L'édition est en write-through — la config reste synchronisée, sans redémarrage.

## Comportement

- **Les règles sont la source unique.** Une règle `@NomCellule=prop` a un double rôle : elle **attache** `prop` aux autres membres d'un groupe graphique contenant une cellule nommée `NomCellule`, ET elle fait de cette cellule un **déclencheur** dont le texte est écrit dans `prop`. La Propagation de propriété ne fait que remplir la **valeur** ; l'attache est le rôle des règles.
- **Ajout / modification** d'une cellule déclencheuse → ARES lit **tout** son texte (sous-`TextElement`, lignes de `TextNodeElement`, cellules imbriquées), joint les fragments par un espace, et écrit le résultat dans **chaque propriété visée par ses règles**, sur **chaque autre membre du groupe qui porte déjà cette propriété**. Une règle `@X=P1|P2` remplit **à la fois** `P1` et `P2` ; deux règles `@X=…` pour la même cellule additionnent leurs propriétés. Lorsque la règle attache et vise dans la même passe, le membre est attaché (par la règle) et valorisé (par la propagation) en une **seule passe**. Les membres portant déjà la valeur ne sont pas réécrits.
- **Aucun membre ne porte la propriété** → rien n'est écrit, et un statut ponctuel vous rappelle d'**ajouter d'abord une règle d'attache** (dans les [Propriétés personnalisées](Proprietes-Personnalisees)).
- **Modification** du texte de la cellule → les valeurs des membres sont mises à jour ; **vider** le texte les efface.
- **Suppression** de la cellule déclencheuse, ou vidage de son texte, sans **aucune autre cellule déclencheuse visant cette propriété** → les valeurs des membres sont **effacées** et la propriété reste attachée. Si l'option **« Supprimer les propriétés vidées après calcul »** (`ARES_Propagation_Detach_Empty`, désactivée par défaut) est active, la propriété est au contraire **détachée** — un membre détaché n'est ré-étiqueté qu'à l'**ajout / modification d'une nouvelle cellule déclencheuse** dans son groupe. Si une **autre cellule déclencheuse visant la même propriété est encore présente**, son texte courant est re-propagé à la place (ni effacé, ni détaché).
- **Plusieurs cellules déclencheuses visant la même propriété dans un même groupe** → la **dernière modifiée impose sa valeur** pour cette propriété, et un statut ponctuel vous en avertit. Les cellules visant des propriétés **différentes** ne rentrent pas en conflit — chacune remplit la sienne. Une seule cellule déclencheuse par propriété est recommandée.

## Variables de configuration

| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Property_Propagation` | False | Interrupteur principal de la fonctionnalité (désactivée par défaut). |
| `ARES_Propagation_Detach_Empty` | False | Si active, une valeur vidée par le calcul (cellule supprimée / texte effacé, sans cellule déclencheuse survivante pour cette propriété) entraîne le **détachement** de la propriété (le tagueur la retire) au lieu d'un simple effacement. Une règle qui impose encore la propriété la ré-attache (vide). |

Les **cellules déclencheuses et les propriétés cibles ne se configurent pas ici** — elles proviennent des règles `@NomCellule=prop` des [Propriétés personnalisées](Proprietes-Personnalisees) (`ARES_Property_Rules`).

## Recommandations

- **Attachez la propriété d'abord.** La propagation n'écrit que dans une propriété qu'une règle des [Propriétés personnalisées](Proprietes-Personnalisees) a déjà attachée — une règle de niveau (`WALLS=Commune`) ou de groupe (`@ETI076=Commune`). Sans règle d'attache correspondante, rien n'est écrit, et un statut vous rappelle d'en ajouter une.
- **Ne déclarez pas la même propriété à la fois dans une règle de niveau et dans une règle `@NomCellule`.** Avec l'option de détachement active, la règle de niveau ré-attacherait la propriété juste après un détachement (les règles gagnent toujours), provoquant un va-et-vient évitable. Choisissez une seule voie d'attache par propriété.
- **Visez une propriété en texte libre (String)** — sans liste de valeurs / picklist — afin que n'importe quel texte de cellule soit accepté. Une propriété contrainte (picklist) refuse un texte hors liste : l'écriture est ignorée et un statut vous en avertit.
- Dans le DGNLib « ARES », gardez le **nom interne de la propriété identique au nom de l'ItemType** (ARES tolère un nom différent via un repli, mais garder les deux identiques reste la convention recommandée).
- **Une seule cellule déclencheuse par propriété** est recommandée ; plusieurs cellules visant la même propriété (la dernière modifiée gagne) déclenchent un avertissement, tandis que des cellules visant des propriétés différentes coexistent proprement.
- **Les cellules partagées ne sont pas prises en charge** (cellules normales uniquement), et la fonctionnalité n'agit que sur le **modèle actif**.
