# Système & configuration

Vérification des mises à jour, langue, gestion des variables et de la configuration, tests et documentation.

## Mise à jour

### CheckForUpdate

```
macro vba run [ARES]CheckForUpdate
```

Vérifie manuellement sur GitHub la présence d'une nouvelle version d'ARES ; ignore les préférences de silence / version ignorée (qui n'affectent que la vérification automatique au démarrage).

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

Exporte la configuration courante vers un fichier :

```
macro vba run [ARES]ExportARESConfig
```

Importe une configuration depuis un fichier :

```
macro vba run [ARES]ImportARESConfig
```

Affiche un résumé de la configuration courante :

```
macro vba run [ARES]ShowARESConfigSummary
```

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

## Documentation

Ouvre ce wiki dans votre navigateur, dans votre langue ARES :

```
macro vba run [ARES]OpenARESWiki
```

➡️ Voir [Variables de configuration](Variables-de-Configuration) pour la liste complète de toutes les variables ARES.
