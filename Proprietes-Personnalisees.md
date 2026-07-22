# Propriétés personnalisées

Attache automatiquement des propriétés personnalisées définies dans le DGNLib (Item Types) aux éléments à leur création ou modification, selon des règles configurables. Les définitions et leurs listes de valeurs vivent dans le DGNLib **ARES** partagé (créées via la boîte Item Types de MicroStation) ; ARES ne fait que les attacher / lire / écrire. Les règles attachent une propriété **par niveau**, **par niveau + type d'élément**, ou **par groupe de cellule** (`@NomCellule`). C'est le seul endroit où les propriétés sont attachées — la [Propagation de propriété](Propagation-de-Propriete) ne fait qu'en remplir les valeurs.

## Commandes

### EditPropertyTaggingOptions

```
macro vba run [ARES]EditPropertyTaggingOptions
```

Ouvre la boîte d'options des propriétés personnalisées — interrupteur principal, liste des propriétés et règles d'attache (les variables ci-dessous). L'édition est en write-through (la config reste synchronisée, sans redémarrage) ; une modification de règle s'applique à chaud au prochain élément créé / modifié.

## Syntaxe des règles

`ARES_Property_Rules` est une liste de règles **séparées par `;`**. Chaque règle s'écrit `sélecteur=prop|prop|…`, où les propriétés à droite du `=` sont **séparées par `|`** et doivent être membres de `ARES_Custom_Property_List`. Un sélecteur est l'un de :

- **`niveau`** — attache à chaque élément de ce niveau MicroStation (insensible à la casse). Exemple : `WALLS=Commune`.
- **`niveau:type`** — restreint à un seul type d'élément. Exemple : `DOORS:Cell=Commune`.
- **`@NomCellule`** — une règle de **groupe de cellule** : attache aux **autres membres du groupe graphique** de toute cellule nommée `NomCellule` (la cellule nommée elle-même n'est pas étiquetée). Exemple : `@ETI076=Commune`.

Exemple réel — une règle de niveau et deux règles de groupe de cellule :

```
ARES_Tranchee=Coupe_Type;@ETI03Z=Repere;@ETI053B=Repere
```

- `ARES_Tranchee=Coupe_Type` → attache `Coupe_Type` à chaque élément du niveau `ARES_Tranchee`.
- `@ETI03Z=Repere` et `@ETI053B=Repere` → attachent `Repere` aux membres du groupe de toute cellule nommée `ETI03Z` / `ETI053B`.

> **Piège des séparateurs :** `;` sépare les **règles**, `|` sépare les **propriétés au sein d'une règle**. `WALLS=Commune|Coupe_Type` est *une* règle attachant deux propriétés ; `WALLS=Commune;DOORS=Coupe_Type` est *deux* règles. Ne les intervertissez pas.

**Édition des règles.** Dans la boîte d'options, les règles s'éditent **une par une** via une liste déroulante modifiable : choisissez une règle pour la charger, éditez-la et validez pour la remplacer, saisissez-en une nouvelle pour l'ajouter, ou videz-la pour la supprimer. Chaque validation est **contrôlée** — une règle malformée (par exemple des propriétés jointes par `|` là où un `;` était attendu) est **refusée** avec le statut `PropertyRuleInvalid` au lieu d'être ignorée silencieusement. Un éditeur en texte brut de toute la chaîne jointe par `;` reste disponible pour coller ou relire une config complète, et il est validé de la même manière.

Une règle de groupe de cellule se marie naturellement avec la [Propagation de propriété](Propagation-de-Propriete) : la règle `@NomCellule` attache la propriété au groupe, et la Propagation de propriété en remplit la valeur à partir du texte de la cellule — attache et valeur en une seule passe.

## Variables de configuration

| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Custom_Property_List` | `Commune\|Coupe_Type` | Liste `\|`-séparée des noms de propriétés personnalisées ARES (chaque nom est à la fois l'ItemType et la propriété dans le DGNLib « ARES »). Ajoutez les vôtres après les avoir créées (ItemType + liste de valeurs) dans le DGNLib. |
| `ARES_Auto_Properties` | True | Interrupteur principal de l'attache automatique des propriétés personnalisées à la création / modification des éléments. |
| `ARES_Property_Rules` | *(vide)* | Règles d'attache, **séparées par `;`** ; chacune s'écrit `sélecteur=prop\|prop`. Sélecteur = `niveau`, `niveau:type`, ou `@NomCellule` (attache aux membres d'un groupe graphique contenant une cellule nommée NomCellule). Exemple : `ARES_Tranchee=Coupe_Type ; @ETI076=Commune`. |
