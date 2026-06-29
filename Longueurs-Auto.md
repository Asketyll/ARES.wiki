# Longueurs automatiques

Écrit la longueur d'une géométrie liée graphiquement dans un motif déclencheur à l'intérieur d'un élément texte, et synchronise éventuellement la couleur du texte.

## Commandes

### ForceUpdateLength

```
macro vba run [ARES]ForceUpdateLength
```

Sélection manuelle d'un élément ; ARES met à jour la longueur sur son texte lié selon les variables ci-dessous.

### EditAutoLengthsOptions

```
macro vba run [ARES]EditAutoLengthsOptions
```

Ouvre la boîte d'options des Longueurs automatiques (configure les variables ci-dessous).

## Variables de configuration

| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Auto_Lengths` | True | Interrupteur principal de l'insertion automatique des longueurs. |
| `ARES_Update_Lengths` | True | Recalcule la longueur quand la géométrie liée change (cette variable et `ARES_Auto_Lengths` doivent être True). |
| `ARES_Length_Triggers` | `(Xx_m)` | Motif(s) déclencheur(s) où la longueur est écrite ; plusieurs possibles, séparés par `\|` (ex. `(Xx_m)\|(Xx_cm)`). |
| `ARES_Length_Trigger_ID` | `Xx_` | Marqueur dans le déclencheur remplacé par la valeur ; doit figurer dans chaque déclencheur. |
| `ARES_Length_Round` | 1 | Nombre de décimales de la longueur insérée. |
| `ARES_Update_Color_With_Length` | True | Synchronise aussi la couleur du texte avec celle de la géométrie liée. |
| `ARES_Only_Color_Update` | True | Mode couleur seule : synchronise la couleur sans toucher à la longueur. |
| `ARES_Update_ATLASCellLabel` | True | Reconstruit la géométrie des cellules d'étiquette ATLAS après une modification de texte. |
| `ARES_Cell_Is_Label_Name` | `ETI076\|ETI01E\|…` | Noms de cellules traitées comme étiquettes ATLAS (séparés par `\|`). |
