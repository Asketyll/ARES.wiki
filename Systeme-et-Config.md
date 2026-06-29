# Système & configuration

Vérification des mises à jour, langue, gestion des variables et de la configuration, tests et documentation.

## Mise à jour

### `macro vba run [ARES]CheckForUpdate`
Vérifie manuellement sur GitHub la présence d'une nouvelle version d'ARES ; ignore les préférences de silence / version ignorée (qui n'affectent que la vérification automatique au démarrage).

| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Update_Mute` | False | Si True, désactive la vérification automatique des mises à jour au démarrage. |
| `ARES_Update_Ignore_Version` | *(vide)* | Version précise ignorée par la vérification automatique. |

## Langue

### `macro vba run [ARES]English` / `macro vba run [ARES]Français`
Force la langue de l'interface ARES. Redémarrez ensuite.

| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Language` | *(vide)* | Langue lue par ARES. Si vide, ARES utilise le `CONNECTUSER_LANGUAGE` de MicroStation. |

## Gestion des variables

- `macro vba run [ARES]ResetARESVariables` — réinitialise toutes les variables ARES à leurs valeurs par défaut.
- `macro vba run [ARES]RemoveARESVariables` — supprime toutes les variables ARES.

## Fichiers de configuration

- `macro vba run [ARES]ExportARESConfig` — exporte la configuration courante vers un fichier.
- `macro vba run [ARES]ImportARESConfig` — importe une configuration depuis un fichier.
- `macro vba run [ARES]ShowARESConfigSummary` — affiche un résumé de la configuration courante.

## Tests

> ⚠️ **Dépassé / non maintenu** — ces commandes ne sont plus tenues à jour et peuvent ne pas refléter le code actuel.

- `macro vba run [ARES]RunARESTests` — exécute tous les tests unitaires d'ARES.
- `macro vba run [ARES]RunARESPerformanceTests` — exécute les tests de performance d'ARES.

## Documentation

- `macro vba run [ARES]OpenARESWiki` — ouvre ce wiki dans votre navigateur, dans votre langue ARES.

➡️ Voir [Variables de configuration](Variables-de-Configuration) pour la liste complète de toutes les variables ARES.
