# Zonage

Génère des zones tampons (« de sécurité ») — frontières à décalage uniforme — autour des éléments trouvés sur le ou les niveaux source.

## Commandes

### EditZoningOptions

```
macro vba run [ARES]EditZoningOptions
```

Ouvre la boîte d'options du Zonage (configure les variables ci-dessous).

### RunZoning

```
macro vba run [ARES]RunZoning
```

Génère les zones tampons : distance depuis `ARES_Zoning_Distance` (2.0 m), **extrémités arrondies**, toutes les zones **fusionnées** en une seule région.

### RunZoning2

```
macro vba run [ARES]RunZoning2
```

Seconde passe plus serrée : distance depuis `ARES_Zoning2_Distance` (0.2 m), **extrémités plates (carrées)**, sous-zones fusionnées par élément mais zones d'éléments différents **non fusionnées**.

## Variables de configuration

| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Zoning_Level` | *(vide)* | Niveau(x) source dont les éléments sont tamponnés (séparés par `\|`). Vide = rien n'est traité. |
| `ARES_Zoning_Distance` | 2.0 | Distance du tampon (unités maîtresses) pour `RunZoning`. |
| `ARES_Zoning2_Distance` | 0.2 | Distance du tampon pour `RunZoning2`. |
| `ARES_Zoning_Output_Level` | ARES_Zoning | Niveau d'écriture des zones générées (également lu par l'Export de zone). |
| `ARES_Zoning_Output_Color` | 5 | Indice de couleur en sortie. |
| `ARES_Zoning_Output_Style` | 0 | Style de trait en sortie. |
| `ARES_Zoning_Output_Weight` | 4 | Épaisseur de trait en sortie. |
