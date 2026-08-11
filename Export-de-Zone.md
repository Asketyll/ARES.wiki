# Export de zone

Calcule la part de la longueur de chaque élément située à l'intérieur des polygones de zone (totale ou partielle), agrège selon une clé choisie, et écrit un récapitulatif par groupe dans un nouveau classeur Excel (`.xlsx`).

## Commandes

### EditZoneExportOptions

```
macro vba run [ARES]EditZoneExportOptions
```

Ouvre la boîte d'options de l'Export de zone (configure les variables ci-dessous).

### ExportLength

```
macro vba run [ARES]ExportLength
```

Lance l'export sur les zones du niveau de zonage et produit le récapitulatif Excel.

## Variables de configuration

| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Zoning_Output_Level` | ARES_Zoning | Niveau de zones dont les polygones servent de régions d'export (partagé avec la sortie du Zonage). |
| `ARES_Zone_Export_Level` | *(vide)* | Limite les éléments mesurés à ce(s) niveau(x), séparés par `\|`. Vide = tous les niveaux. Les niveaux inexistants sont ignorés (signalés dans la barre de statut). |
| `ARES_Zone_Export_Group_By` | Style | Clé de regroupement des lignes : `Style`, `Level`, `Color` ou `ID` (une ligne par élément ; affiché « vide » dans les options). |
| `ARES_Zone_Export_Per_Zone` | False | Si True, répartit chaque groupe par zone : format long `Zone \| groupe \| longueur`, une ligne par (zone × groupe) ; les zones de même nom restent des lignes distinctes, mais la cellule du nom de zone est fusionnée visuellement sur ses lignes (avec un quadrillage fin). False (défaut) = regroupement global classique. |
| `ARES_Zone_Export_Zone_Property` | *(vide)* | Propriété personnalisée (l'un des ItemTypes créés dans le DGNLib « ARES ») portée par l'**élément zone**, dont la valeur étiquette chaque zone dans la colonne `Zone`. Vide, ou absente sur une zone donnée → cette zone est numérotée `Zone 1`, `Zone 2`, … Utilisée uniquement quand `ARES_Zone_Export_Per_Zone` vaut True. |
| `ARES_Zone_Export_Round` | 2 | Nombre de décimales des longueurs exportées. |
| `ARES_Zone_Export_Use_Dialog` | True | True = boîte d'enregistrement ; False = chemin horodaté automatique à côté du fichier de dessin. |
| `ARES_Zone_Export_Sheet_Name` | Export | Nom de l'onglet dans le classeur produit. |
| `ARES_Zone_Export_Excel_Visible` | False | True = laisse le classeur ouvert et visible dans Excel après l'export ; False = silencieux (classeur fermé, Excel quitté s'il a été lancé par ARES). |
