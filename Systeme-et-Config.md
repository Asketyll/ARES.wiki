# Système & configuration

Vérification des mises à jour, langue, gestion des variables et de la configuration, tests et documentation.

## Mise à jour

### CheckForUpdate

```
macro vba run [ARES]CheckForUpdate
```

Vérifie manuellement sur GitHub la présence d'une nouvelle version d'ARES ; ignore les préférences de silence / version ignorée (qui n'affectent que la vérification automatique au démarrage).

Accepter une mise à jour ferme MicroStation : les fichiers sont remplacés dès qu'il les a libérés, puis une boîte affiche le déroulé ligne à ligne — ce qui a été téléchargé, ce qui a atterri où, et le verdict. Chaque fichier est confronté à l'empreinte SHA-256 publiée avec la release, après téléchargement puis une fois en place ; une installation partielle est donc signalée comme telle et reproposée au démarrage suivant au lieu d'être considérée comme faite. Les mêmes lignes s'accumulent dans `C:\ARES\ARES_update.log`.

| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Update_Mute` | False | Si True, désactive la vérification automatique des mises à jour au démarrage. |
| `ARES_Update_Ignore_Version` | *(vide)* | Version précise ignorée par la vérification automatique. |

## Langue

Force la langue de l'interface ARES. Redémarrez ensuite.

```
macro vba run [ARES]English
```

```
macro vba run [ARES]Français
```

| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Language` | *(vide)* | Langue lue par ARES. Si vide, ARES utilise le `CONNECTUSER_LANGUAGE` de MicroStation. |

## Positions des fenêtres

Les fenêtres d'options mémorisent leur dernier emplacement à l'écran — d'une session MicroStation à l'autre et en configuration multi-écran. Pour oublier toutes les positions enregistrées et recentrer les fenêtres actuellement ouvertes :

```
macro vba run [ARES]ResetFormPositions
```

| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Form_Layout` | *(vide)* | Interne — dernier emplacement de chaque fenêtre (pourcentage du bureau virtuel). Géré automatiquement ; à ne pas modifier à la main. |

## Recalcul

Force ARES à réévaluer complètement le ou les éléments sélectionnés — étiquetage de propriétés, calcul de propriétés, actuateur de propriétés et rendu de propriétés — puis propage aux éléments liés exactement comme le ferait une modification normale. À utiliser quand une modification ne semble pas s'être propagée instantanément — par exemple, éditer la valeur d'une custom property directement via la palette Properties native de MicroStation peut occasionnellement ne pas se répercuter tout de suite sur les éléments liés :

```
macro vba run [ARES]RecalculateSelection
```

Sélectionnez d'abord le ou les éléments ; une sélection vide est signalée sur la barre de statut.

## Gestion des variables

Réinitialise toutes les variables ARES à leurs valeurs par défaut :

```
macro vba run [ARES]ResetARESVariables
```

Supprime toutes les variables ARES :

```
macro vba run [ARES]RemoveARESVariables
```

## Fichiers de configuration

Exporte la configuration courante vers un fichier. La boîte d'enregistrement s'ouvre dans `C:\ARES\Thème` (créé au besoin) : un export apparaît donc aussi parmi les thèmes :

```
macro vba run [ARES]ExportARESConfig
```

Importe une configuration depuis un fichier. Elle s'applique immédiatement, fenêtres d'options ouvertes comprises :

```
macro vba run [ARES]ImportARESConfig
```

Affiche un résumé de la configuration courante :

```
macro vba run [ARES]ShowARESConfigSummary
```

## Thèmes de configuration

Un thème est un ensemble nommé de réglages métier — règles d'étiquetage et de calcul, niveaux, options d'export et de rapport — conservé dans un fichier `.cfg` du dossier `C:\ARES\Thème`. Ouvre la fenêtre des thèmes :

```
macro vba run [ARES]OpenARESThemes
```

Choisir un thème dans la liste le charge immédiatement : ses réglages remplacent les réglages actuels et s'appliquent dès le prochain élément modifié, sans redémarrage ; un réglage absent du fichier garde sa valeur. **Enregistrer** (ou Entrée dans la zone du nom) enregistre les réglages actuels sous le nom saisi, en demandant confirmation avant d'écraser un thème existant. La langue, la position des fenêtres, les choix de mise à jour et les réglages du suivi des modifications ne sont jamais chargés depuis un thème ni enregistrés dans un thème. Pour supprimer ou renommer un thème, passez par l'Explorateur Windows.

| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Theme_Current` | *(vide)* | Le thème chargé ou enregistré en dernier depuis la fenêtre des thèmes, affiché à sa réouverture. Géré automatiquement ; `ImportARESConfig` le vide. |

## Tests

> ⚠️ **Dépassé / non maintenu** — ces commandes ne sont plus tenues à jour et peuvent ne pas refléter le code actuel.

Exécute tous les tests unitaires d'ARES :

```
macro vba run [ARES]RunARESTests
```

Exécute les tests de performance d'ARES :

```
macro vba run [ARES]RunARESPerformanceTests
```

## Diagnostics

Écrit dans le fichier journal la trace de la dernière pile d'appels interne d'ARES, à la demande — utile pour signaler un bug, en montrant quels modules ARES se sont enchaînés lors d'une modification donnée :

```
macro vba run [ARES]LogCallStack
```

Chaque erreur journalisée inclut déjà automatiquement la chaîne d'appels qui y a mené ; cette commande ne sert donc qu'à capturer un traitement normal (sans erreur) pour le débogage.

## Documentation

Ouvre ce wiki dans votre navigateur, dans votre langue ARES :

```
macro vba run [ARES]OpenARESWiki
```

➡️ Voir [Variables de configuration](Variables-de-Configuration) pour la liste complète de toutes les variables ARES.
