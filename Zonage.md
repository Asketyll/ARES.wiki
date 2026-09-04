# Zonage

Génère des zones tampons (« de sécurité ») — frontières à décalage uniforme — autour des éléments trouvés sur le ou les niveaux source.

Deux commandes partagent le même moteur géométrique mais ont des **jeux d'options et boîtes de dialogue indépendants** :
- **`RunZoning`** — zones larges, **fusionnées** (`ARES_Zoning_*`).
- **`RunOutline`** — contours serrés par élément (`ARES_Outline_*`).

## Commandes

### EditZoningOptions

```
macro vba run [ARES]EditZoningOptions
```

Ouvre la boîte d'options du Zonage (configure les variables `ARES_Zoning_*` ci-dessous).

### RunZoning

```
macro vba run [ARES]RunZoning
```

Génère les zones tampons : distance depuis `ARES_Zoning_Distance` (2.0 m), **extrémités arrondies**, toutes les zones **fusionnées** en une seule région.

### EditOutlineOptions

```
macro vba run [ARES]EditOutlineOptions
```

Ouvre la boîte d'options du Contour (configure les variables `ARES_Outline_*` ci-dessous).

### RunOutline

```
macro vba run [ARES]RunOutline
```

Passe plus serrée par élément, avec ses **propres** options : distance depuis `ARES_Outline_Distance` (0.2 m), **extrémités plates (carrées)**, sous-zones fusionnées par élément mais zones d'éléments différents **non fusionnées**.

## Variables de configuration

### Zonage (`RunZoning`)

| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Zoning_Level` | *(vide)* | Niveau(x) source dont les éléments sont tamponnés (séparés par `\|`). Vide = rien n'est traité. |
| `ARES_Zoning_Distance` | 2.0 | Distance du tampon (unités maîtresses) pour `RunZoning`. |
| `ARES_Zoning_Cleanup_Factor` | 1.0 | Ajuste d'un seul réglage tous les seuils de nettoyage du contour — les micro-segments, les éclats plats et les fragments que la fusion laisse le long d'une zone. `0` désactive le nettoyage et conserve le contour fusionné brut ; `1` est le réglage normal ; au-delà de `1`, le nettoyage en retire davantage. Ne modifie ni la taille ni la forme de la zone. |
| `ARES_Zoning_Output_Level` | ARES_Zoning | Niveau d'écriture des zones générées (également lu par l'Export de zone). |
| `ARES_Zoning_Output_Color` | 5 | Indice de couleur en sortie. |
| `ARES_Zoning_Output_Style` | 0 | Style de trait en sortie. |
| `ARES_Zoning_Output_Weight` | 4 | Épaisseur de trait en sortie. |

### Contour (`RunOutline`)

| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Outline_Level` | *(vide)* | Niveau(x) source pour `RunOutline` (séparés par `\|`). Vide = rien n'est traité. |
| `ARES_Outline_Distance` | 0.2 | Distance du tampon (unités maîtresses) pour `RunOutline`. |
| `ARES_Outline_Output_Level` | ARES_Outline | Niveau d'écriture des contours générés. |
| `ARES_Outline_Output_Color` | 5 | Indice de couleur en sortie. |
| `ARES_Outline_Output_Style` | 0 | Style de trait en sortie. |
| `ARES_Outline_Output_Weight` | 4 | Épaisseur de trait en sortie. |
