# Variables de configuration

Chaque variable ARES est une **variable de configuration MicroStation**. Définissez-les dans la configuration de MicroStation, ou via les boîtes d'options des fonctionnalités et les commandes [Système & configuration](Systeme-et-Config).

## Longueurs automatiques (retiré)

La fonctionnalité n'existe plus — voir [Longueurs automatiques](Longueurs-Auto). Seules ces deux variables subsistent, et **aucun code ne les lit** : elles sont conservées pour que vous puissiez retrouver le motif déclencheur utilisé par votre site pendant la conversion manuelle des anciens dessins. Toutes les autres variables des Longueurs automatiques ont été soit supprimées, soit déplacées vers la section de leur nouveau propriétaire ci-dessous.

| Variable | Défaut | Rôle |
|----------|--------|------|

## Zonage
| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Zoning_Level` | *(vide)* | Niveau(x) source à tamponner (séparés par `\|`). |
| `ARES_Zoning_Distance` | 2.0 | Distance du tampon (m) pour `RunZoning`. |
| `ARES_Zoning_Output_Level` | ARES_Zoning | Niveau de sortie des zones (aussi lu par l'Export de zone). |
| `ARES_Zoning_Output_Color` | 5 | Indice de couleur en sortie. |
| `ARES_Zoning_Output_Style` | 0 | Style de trait en sortie. |
| `ARES_Zoning_Output_Weight` | 4 | Épaisseur de trait en sortie. |

## Contour

Variante de zonage serré par élément (`RunOutline` / `EditOutlineOptions`) avec son propre jeu d'options.

| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Outline_Level` | *(vide)* | Niveau(x) source pour `RunOutline` (séparés par `\|`). |
| `ARES_Outline_Distance` | 0.2 | Distance du tampon (m) pour `RunOutline`. |
| `ARES_Outline_Output_Level` | ARES_Outline | Niveau de sortie des contours. |
| `ARES_Outline_Output_Color` | 5 | Indice de couleur en sortie. |
| `ARES_Outline_Output_Style` | 0 | Style de trait en sortie. |
| `ARES_Outline_Output_Weight` | 4 | Épaisseur de trait en sortie. |

## Export de zone
| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Zone_Export_Level` | *(vide)* | Limite les éléments mesurés à ce(s) niveau(x) (séparés par `\|`) ; vide = tous les niveaux ; niveaux inexistants ignorés. |
| `ARES_Zone_Export_Group_By` | Style | Clé de regroupement : `Style`, `Level`, `Color` ou `ID` (une ligne par élément). |
| `ARES_Zone_Export_Per_Zone` | False | Répartit chaque groupe par zone (format long `Zone \| groupe \| longueur`, une ligne par zone×groupe ; zones de même nom en lignes distinctes, cellule du nom fusionnée visuellement). False = regroupement global classique. |
| `ARES_Zone_Export_Zone_Property` | *(vide)* | Propriété personnalisée (l'un des ItemTypes créés dans le DGNLib « ARES ») portée par l'élément zone, dont la valeur étiquette chaque zone. Vide ou absente sur une zone → `Zone 1`, `Zone 2`, … Utilisée uniquement quand `ARES_Zone_Export_Per_Zone` vaut True. |
| `ARES_Zone_Export_Round` | 2 | Nombre de décimales des longueurs exportées. |
| `ARES_Zone_Export_Use_Dialog` | True | Boîte d'enregistrement (True) ou chemin horodaté automatique (False). |
| `ARES_Zone_Export_Sheet_Name` | Export | Nom de l'onglet du classeur. |
| `ARES_Zone_Export_Excel_Visible` | False | Laisse le classeur ouvert/visible (True) ou silencieux (False). |

## Rapport de câbles

Une ligne Excel par câble — repères d'extrémité, nature, longueur, longueur de tranchée par nature de sol ; câbles aériens sur leur propre feuille (`ExportCableReport` / `EditCableReportOptions`). Voir [Rapport de câbles](Rapport-de-Cables).

| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_CableReport_Cable_Level` | *(vide)* | **Obligatoire.** Niveau(x) des câbles, aériens et souterrains (séparés par `\|`) ; niveaux inexistants ignorés, aucun existant = arrêt. |
| `ARES_CableReport_Zone_Level` | *(vide)* | Niveau des zones de tranchée ; vide = `ARES_Outline_Output_Level` ; aucune zone → pas de colonnes de nature de sol. |
| `ARES_CableReport_Repere_Property` | Repere | Propriété personnalisée lue sur chaque cellule d'extrémité. |
| `ARES_CableReport_Nature_Property` | Nature | Propriété personnalisée portant la nature/type d'un câble souterrain, lue d'abord sur le câble, puis sur son groupe. |
| `ARES_CableReport_Aerial_Nature_Property` | *(vide)* | Propriété personnalisée portant la nature/type d'un câble aérien, lue de la même façon ; ses câbles vont sur leur propre feuille, sans mesure par zone. Vide = pas de feuille aérienne. |
| `ARES_CableReport_Longueur_Property` | Longueur | Propriété personnalisée lue sur le groupe du câble pour sa longueur totale. |
| `ARES_CableReport_Zone_Property` | Coupe_Type | Propriété personnalisée lue sur chaque zone ; une colonne par valeur distincte. |
| `ARES_CableReport_Search_Radius` | 2.0 | Rayon de recherche (unités maître) autour de chaque extrémité de câble pour la cellule Repère. |
| `ARES_CableReport_Cross_Factor` | 3.5 | Multiplie `ARES_Outline_Distance` pour donner la longueur qu'un câble doit DÉPASSER dans une zone pour y être considéré comme occupant. La largeur de tranchée vaut deux fois cette distance : un facteur 2 correspond donc exactement à une largeur, soit la valeur d'un croisement perpendiculaire ; les croisements obliques sont plus longs, d'où la valeur par défaut de 3,5. Augmentez-la là où les câbles se croisent à angle très faible. À 0, le filtre est désactivé. |
| `ARES_CableReport_Round` | 2 | Nombre de décimales des sommes de longueur par nature de sol. |
| `ARES_CableReport_Excel_Visible` | False | Laisse le classeur ouvert/visible (True) ou silencieux (False). |

## Découpe de région
| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_RegionSplit_Keep_Original` | False | Conserve la région d'origine (True) ou la supprime (False). |
| `ARES_RegionSplit_Collinear_Tol` | 0.000001 | Epsilon géométrique ; pilote la demi-largeur du couteau de coupe. |
| `ARES_RegionSplit_Stroke_Tol` | 0.01 | Écart de corde maximal lors de la densification des frontières courbes. |
| `ARES_RegionMerge_Keep_Originals` | False | Conserve les deux régions d'origine (True) ou les supprime (False). |

## Niveaux des modèles papier

Affiche tous les niveaux, dans toutes les vues ouvertes, des modèles papier dont le nom correspond, ainsi que ceux de leurs références (`ActivateSheetLevels` / `EditSheetLevelsOptions`). Voir [Niveaux des modèles papier](Niveaux-des-Modeles-Papier).

| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Sheet_Levels_Model_Name` | `*Folio*` | Nom(s) de modèle papier dont les niveaux sont activés. Insensible à la casse, jokers `*` / `?`, alternatives séparées par `\|` (les espaces autour d'un séparateur sont ignorés ; `[` / `]` ne sont pas gérés). Le motif est comparé au nom entier : écrivez `*Folio*` pour « contient ». Vide = rien n'est traité. |
| `ARES_Sheet_Levels_Attachments` | True | Active aussi les niveaux de tout ce qu'un modèle papier retenu référence. False = uniquement les niveaux propres des folios. |

## Propriétés personnalisées
| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Auto_Properties` | True | Interrupteur principal de l'attache automatique des propriétés personnalisées à la création / modification des éléments. |
| `ARES_Property_Rules` | *(vide)* | Règles d'attache séparées par `;` ; chacune s'écrit `[@] condition [& condition…] = prop\|prop`, où une condition est `[!]Lvl[nom]` / `Cell[nom]` / `Type[type]` (`&` = ET, `!` = négation, `*`/`?` = jokers, `@` en tête = attache aux autres membres du groupe). Exemple : `Type[Cell]&!Cell[ETIREF]=Repere ; @Cell[ETI0*]=Commune`. Voir [Propriétés personnalisées](Proprietes-Personnalisees) pour la syntaxe complète. |

## Calcul de propriété

Moteur de calcul de valeur — remplit les valeurs des propriétés selon les règles de calcul (`ARES_Calc_Rules`). Voir [Calcul de propriété](Calcul-de-Propriete).

| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Property_Calc` | True | Interrupteur principal du moteur de Calcul de propriété. |
| `ARES_Calc_Rules` | *(vide)* | Règles de calcul séparées par `;` ; chacune s'écrit `Prop[nom] [& condition…] = Source` (l'enveloppe `Prop[...]` est obligatoire), où Source est une source GROUPE lue sur une cellule ou un niveau correspondant du groupe — `GroupCellText[motif]` (texte) / `GroupCellCoord[motif]` (coordonnées) / `GroupCellId[motif]` (identifiant) / `GroupCellLvl[motif]` (nom de niveau) / `GroupCellColor[motif]` (couleur) / `GroupCellStyle[motif]` (nom du style de trait) / `GroupCellWeight[motif]` (épaisseur de trait) / `GroupLvlColor[motif]` / `GroupLvlStyle[motif]` / `GroupLvlWeight[motif]` (idem, mais le membre correspondant est trouvé par son nom de NIVEAU, tout type d'élément) / `GroupLength[n]` (longueur de la première géométrie liée du groupe) / `GroupColor` (couleur du premier élément LIÉ, aucun nom/niveau à faire correspondre, n'inclut PAS l'élément lui-même) / `GroupProp[propriété]` (valeur d'une autre propriété sur le premier élément LIÉ qui la porte avec une vraie valeur, n'inclut PAS l'élément lui-même) — ou une source PROPRE lue sur l'élément lui-même — `Value[texte]` (fixe) / `Coord[n]` / `Id` / `Lvl` / `Color` / `Style` / `Weight` / `Length[n]` ; un `motif` peut lister plusieurs alternatives séparées par `\|`. La première règle qui correspond par propriété gagne (règles spécifiques d'abord). Exemple : `Prop[Repere]=GroupCellText[ETI*] ; Prop[XY]=Coord ; Prop[Coordonnee]=GroupCellCoord[ASUF*|SP0*] ; Prop[Longueur]=GroupLength[1]`. Voir [Calcul de propriété](Calcul-de-Propriete) pour la syntaxe complète. |
| `ARES_Calc_Detach_Empty` | False | Si active, une propriété dont la valeur calculée finit vide est **détachée** (via le tagueur) au lieu d'être conservée vide ; une règle qui l'impose encore la ré-attache (vide). |
| `ARES_Length_Round` | 1 | Nombre de décimales par défaut des sources `Length` / `GroupLength`. Modifiable depuis le panneau d'options du Calcul de propriété. |

## Rendu des propriétés

Affiche la valeur d'une propriété dans un texte : un jeton `Prop[Nom]` est intégralement remplacé par la valeur, puis maintenu à jour. Voir [Rendu des propriétés](Rendu-des-Proprietes).

| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Text_Render` | True | Interrupteur principal du moteur de Rendu des propriétés. Désactivé, aucun texte ni aucun lien n'est jamais écrit. |
| `ARES_Update_ATLASCellLabel` | True | Reconstruit la géométrie de la cellule d'étiquette ATLAS après modification de son texte. Modifiable depuis le panneau d'options du Rendu des propriétés. |
| `ARES_Cell_Is_Label_Name` | `ETI076\|ETI01E\|…` | Noms de cellules traitées comme étiquettes ATLAS (séparés par `\|`). Modifiable depuis le panneau d'options du Rendu des propriétés. |

## Actionneur de propriété

Écrit un attribut graphique (Couleur, Niveau) À PARTIR DE la valeur d'une propriété personnalisée — l'inverse de tous les autres moteurs. Voir [Actionneur de propriété](Actionneur-de-Propriete).

| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Actuate_Color` | False | Interrupteur : reflète la propriété réservée `ARES_Color` sur l'attribut Couleur propre de l'élément. |
| `ARES_Actuate_Level` | False | Interrupteur : reflète la propriété réservée `ARES_Lvl` sur l'attribut Niveau propre de l'élément. |

## Mise à jour & langue
| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Update_Mute` | False | Désactive la vérification automatique au démarrage. |
| `ARES_Update_Ignore_Version` | *(vide)* | Version ignorée par la vérification automatique. |
| `ARES_Language` | *(vide)* | Langue forcée de l'interface ; vide = `CONNECTUSER_LANGUAGE` de MicroStation. |

## Général / automatique (sans commande)
| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Round` | 2 | Arrondi décimal par défaut utilisé par les calculs de longueur. |
| `ARES_Bulk_Threshold` | 10 | Nombre d'événements de changement dans l'intervalle qui déclenche la suspension automatique du suivi des modifications. |
| `ARES_Bulk_Interval` | 1000 | Fenêtre temporelle de détection des lots (ms). |
| `ARES_Direct_Processing` | True | Traite chaque modification d'élément immédiatement plutôt qu'au prochain temps mort. Mettre à `False` pour revenir à l'ancien comportement différé (en file d'attente). |
| `ARES_Group_Split_Guard` | True | Quand une coupure laisse plusieurs morceaux de câble dans le même groupe graphique - en coupant un câble par un point, par exemple - et qu'un élément de ce groupe porte une propriété personnalisée, ARES demande quoi faire : **Oui** sépare le groupe (chaque morceau reçoit son propre groupe, et chaque autre élément rejoint le morceau le plus proche), **Non** garde tout tel quel, **Annuler** annule la coupure (Échap et la croix font de même). Mettre à `False` pour ne jamais poser la question. |
| `ARES_Form_Layout` | *(vide)* | Position à laquelle chaque panneau ARES a été laissé à l'écran. Écrite par ARES quand vous déplacez un panneau ; elle n'est pas destinée à être modifiée à la main. La vider ramène tous les panneaux à leur position par défaut. |
| `ARES_Theme_Current` | *(vide)* | Le thème chargé ou enregistré en dernier depuis la fenêtre des thèmes (`OpenARESThemes`), affiché à sa réouverture. Écrite par ARES ; `ImportARESConfig` la vide. Ne fait jamais partie d'un thème. Voir [Système & configuration](Systeme-et-Config). |
