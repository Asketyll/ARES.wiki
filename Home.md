# WIKI OF ARES

<details>
  <summary><strong>English :</strong></summary>
  <p>List of commands (Key-in) and the ARES configuration variables each one uses.<br>
  Run a command with: <code>macro vba run [ARES]CommandName</code><br>
  Set a variable in MicroStation's configuration variables (or via the Configuration commands below).</p>

  <h4>Update:</h4>
     <p>macro vba run [ARES]CheckForUpdate <br><em>Manually checks GitHub for a newer ARES release; bypasses the mute / ignore-version preferences.</em></p>
     <ul>
       <li><code>ARES_Update_Mute</code> (default: False) — when True, silences the <em>automatic</em> startup update check. Useful to stop recurring prompts. This key-in ignores it.</li>
       <li><code>ARES_Update_Ignore_Version</code> (default: empty) — a specific release the automatic check skips. This key-in ignores it.</li>
     </ul>

  <h4>Language:</h4>
     <p>macro vba run [ARES]English <br><em>Forces the ARES GUI to English.</em><br>
     macro vba run [ARES]Français <br><em>Forces the ARES GUI to French.</em></p>
     <ul>
       <li><code>ARES_Language</code> (default: empty) — language read by ARES. When empty, ARES falls back to MicroStation's <code>CONNECTUSER_LANGUAGE</code> (set by Bentley Connect with your account). The key-ins above set this variable; restart afterwards.</li>
     </ul>

  <h4>AutoLengths:</h4>
     <p>macro vba run [ARES]EditAutoLengthsOptions <br><em>Opens the AutoLengths options GUI (the place to configure the variables below).</em></p>
     <ul>
       <li><code>ARES_Auto_Lengths</code> (default: True) — master switch: enable automatic length insertion.</li>
       <li><code>ARES_Update_Lengths</code> (default: True) — recompute the length when the linked geometry changes (both this and ARES_Auto_Lengths must be True).</li>
       <li><code>ARES_Length_Triggers</code> (default: <code>(Xx_m)</code>) — trigger pattern(s) in the text where the length is written; multiple allowed, separated by <code>|</code> (e.g. <code>(Xx_m)|(Xx_cm)</code>).</li>
       <li><code>ARES_Length_Trigger_ID</code> (default: <code>Xx_</code>) — placeholder inside the trigger that gets replaced by the value. Must appear in every trigger.</li>
       <li><code>ARES_Length_Round</code> (default: 1) — decimal places for the inserted length.</li>
       <li><code>ARES_Update_Color_With_Length</code> (default: True) — also sync the text color to the linked geometry's color.</li>
       <li><code>ARES_Only_Color_Update</code> (default: True) — color-only mode: sync color without touching the length.</li>
       <li><code>ARES_Update_ATLASCellLabel</code> (default: True) — also rebuild ATLAS leader-label cell geometry after a text edit.</li>
       <li><code>ARES_Cell_Is_Label_Name</code> (default: <code>ETI076|ETI01E|ETI01F|ETI01K|ETI01M|ETI01N|ETI01O</code>) — cell names treated as ATLAS labels (<code>|</code> separated).</li>
     </ul>
     <p>macro vba run [ARES]ForceUpdateLength <br><em>Manually pick an element and update the length string on its linked text. Uses the AutoLengths variables above (triggers, rounding, color).</em></p>

  <h4>Zoning:</h4>
     <p>macro vba run [ARES]EditZoningOptions <br><em>Opens the Zoning options GUI (the place to configure the variables below).</em></p>
     <ul>
       <li><code>ARES_Zoning_Level</code> (default: empty) — source level name(s) whose elements get buffered (<code>|</code> separated). Empty = nothing is processed.</li>
       <li><code>ARES_Zoning_Distance</code> (default: 2.0) — buffer distance in master units for <code>RunZoning</code>.</li>
       <li><code>ARES_Zoning_Output_Level</code> (default: ARES_Zoning) — level the generated zones are written to (also the level read by Zone Export).</li>
       <li><code>ARES_Zoning_Output_Color</code> (default: 5) — output color index.</li>
       <li><code>ARES_Zoning_Output_Style</code> (default: 0) — output line style.</li>
       <li><code>ARES_Zoning_Output_Weight</code> (default: 4) — output line weight.</li>
       <li><code>ARES_Zoning2_Distance</code> (default: 0.2) — buffer distance for <code>RunZoning2</code>.</li>
     </ul>
     <p>macro vba run [ARES]RunZoning <br><em>Generates buffer zones around the source-level elements: distance from ARES_Zoning_Distance (2.0 m), rounded caps, all zones merged into one region.</em></p>
     <p>macro vba run [ARES]RunZoning2 <br><em>Tighter second pass: distance from ARES_Zoning2_Distance (0.2 m), flat (square) caps, per-element sub-zones fused but zones from different elements left unmerged.</em></p>

  <h4>Zone Export:</h4>
     <p>macro vba run [ARES]EditZoneExportOptions <br><em>Opens the Zone Export options GUI (the place to configure the variables below).</em></p>
     <ul>
       <li><code>ARES_Zoning_Output_Level</code> (default: ARES_Zoning) — the zone level whose polygons are used as export regions (shared with Zoning output).</li>
       <li><code>ARES_Zone_Export_Group_By</code> (default: Style) — grouping key for the exported rows: <code>Style</code>, <code>Level</code>, or <code>Color</code>.</li>
       <li><code>ARES_Zone_Export_Round</code> (default: 2) — decimal places for exported lengths.</li>
       <li><code>ARES_Zone_Export_Use_Dialog</code> (default: True) — True = prompt with a Save dialog; False = auto-generate a timestamped path next to the design file.</li>
       <li><code>ARES_Zone_Export_Sheet_Name</code> (default: Export) — worksheet tab name in the output workbook.</li>
       <li><code>ARES_Zone_Export_Excel_Visible</code> (default: False) — True = open the workbook in Excel after export; False = silent/headless export.</li>
     </ul>
     <p>macro vba run [ARES]ExportLength <br><em>Computes each element's length (full or partial) lying inside the zone polygons on the zone level, aggregates by the chosen key, and writes a per-group summary to a new Excel workbook (.xlsx).</em></p>

  <h4>Region Split:</h4>
     <p>macro vba run [ARES]SplitRegion <br><em>Cuts a closed region (Shape / ComplexShape) into two with a single datapoint on its boundary: the cut runs perpendicular to the local edge across the interior. Both halves inherit the original's level + symbology.</em></p>
     <ul>
       <li><code>ARES_RegionSplit_Keep_Original</code> (default: False) — False = the original region is deleted after the two halves are written; True = it is kept alongside them.</li>
       <li><code>ARES_RegionSplit_Collinear_Tol</code> (default: 0.000001) — geometric epsilon (degenerate-segment / coincident-point threshold); also drives the cut-knife half-width.</li>
       <li><code>ARES_RegionSplit_Stroke_Tol</code> (default: 0.01) — max chordal deviation when densifying a curved boundary into a polyline; smaller = closer-to-radial cut on arcs.</li>
     </ul>

  <h4>Variable Management:</h4>
     <p>macro vba run [ARES]ResetARESVariables <br><em>Resets all ARES variables to their default values.</em></p>
     <p>macro vba run [ARES]RemoveARESVariables <br><em>Removes all ARES variables.</em></p>

  <h4>Configuration Management:</h4>
     <p>macro vba run [ARES]ExportARESConfig <br><em>Exports the current ARES configuration to a file.</em></p>
     <p>macro vba run [ARES]ImportARESConfig <br><em>Imports an ARES configuration from a file.</em></p>
     <p>macro vba run [ARES]ShowARESConfigSummary <br><em>Displays a summary of the current configuration.</em></p>

  <h4>Testing:</h4>
     <p>macro vba run [ARES]RunARESTests <br><em>Runs all ARES unit tests.</em></p>
     <p>macro vba run [ARES]RunARESPerformanceTests <br><em>Runs the ARES performance tests.</em></p>
     <ul>
       <li><code>ARES_Unit_testing</code> (default: <em>I'm a ARES test unit variable</em>) — sample variable exercised by the test suite.</li>
     </ul>

  <h4>Documentation:</h4>
     <p>macro vba run [ARES]OpenARESWiki <br><em>Opens this ARES wiki in the default browser.</em></p>

  <h4>Automatic behaviors (no key-in):</h4>
     <ul>
       <li><code>ARES_Bulk_Threshold</code> (default: 10) / <code>ARES_Bulk_Interval</code> (default: 1000 ms) — bulk-operation detection: if this many change events occur within the interval, ARES auto-suspends change tracking (performance during merges/reprojections), then resumes when idle.</li>
       <li><code>ARES_License_Recheck_Interval</code> (default: 3600 s, range 60–86400) — how often the license is re-validated in the background; features shut down within one interval of a revocation.</li>
     </ul>
</details>

<details>
  <summary><strong>Français :</strong></summary>
  <p>Liste des commandes (Key-in) et des variables de configuration ARES utilisées par chacune.<br>
  Lancer une commande avec : <code>macro vba run [ARES]NomDeCommande</code><br>
  Définir une variable dans les variables de configuration de MicroStation (ou via les commandes de Configuration plus bas).</p>

  <h4>Mise à jour :</h4>
     <p>macro vba run [ARES]CheckForUpdate <br><em>Vérifie manuellement sur GitHub si une nouvelle version d'ARES existe ; contourne les préférences mute / ignore-version.</em></p>
     <ul>
       <li><code>ARES_Update_Mute</code> (défaut : False) — si True, coupe la vérification <em>automatique</em> au démarrage. Utile pour stopper les rappels répétés. Ce key-in l'ignore.</li>
       <li><code>ARES_Update_Ignore_Version</code> (défaut : vide) — une version précise que la vérif automatique ignore. Ce key-in l'ignore.</li>
     </ul>

  <h4>Langue :</h4>
     <p>macro vba run [ARES]English <br><em>Force l'interface ARES en anglais.</em><br>
     macro vba run [ARES]Français <br><em>Force l'interface ARES en français.</em></p>
     <ul>
       <li><code>ARES_Language</code> (défaut : vide) — langue lue par ARES. Si vide, ARES se rabat sur <code>CONNECTUSER_LANGUAGE</code> de MicroStation (définie par Bentley Connect via votre compte). Les key-ins ci-dessus définissent cette variable ; redémarrer ensuite.</li>
     </ul>

  <h4>AutoLengths :</h4>
     <p>macro vba run [ARES]EditAutoLengthsOptions <br><em>Ouvre l'interface des options AutoLengths (où configurer les variables ci-dessous).</em></p>
     <ul>
       <li><code>ARES_Auto_Lengths</code> (défaut : True) — interrupteur principal : active l'insertion automatique de longueur.</li>
       <li><code>ARES_Update_Lengths</code> (défaut : True) — recalcule la longueur quand la géométrie liée change (ARES_Auto_Lengths et celle-ci doivent être True).</li>
       <li><code>ARES_Length_Triggers</code> (défaut : <code>(Xx_m)</code>) — motif(s) déclencheur(s) dans le texte où la longueur est écrite ; plusieurs possibles, séparés par <code>|</code> (ex. <code>(Xx_m)|(Xx_cm)</code>).</li>
       <li><code>ARES_Length_Trigger_ID</code> (défaut : <code>Xx_</code>) — marqueur dans le déclencheur remplacé par la valeur. Doit être présent dans chaque déclencheur.</li>
       <li><code>ARES_Length_Round</code> (défaut : 1) — décimales de la longueur insérée.</li>
       <li><code>ARES_Update_Color_With_Length</code> (défaut : True) — synchronise aussi la couleur du texte avec celle de la géométrie liée.</li>
       <li><code>ARES_Only_Color_Update</code> (défaut : True) — mode couleur seule : synchronise la couleur sans toucher à la longueur.</li>
       <li><code>ARES_Update_ATLASCellLabel</code> (défaut : True) — reconstruit aussi la géométrie des cellules-étiquettes ATLAS après édition du texte.</li>
       <li><code>ARES_Cell_Is_Label_Name</code> (défaut : <code>ETI076|ETI01E|ETI01F|ETI01K|ETI01M|ETI01N|ETI01O</code>) — noms de cellules traitées comme étiquettes ATLAS (séparés par <code>|</code>).</li>
     </ul>
     <p>macro vba run [ARES]ForceUpdateLength <br><em>Sélectionne manuellement un élément et met à jour la chaîne de longueur sur son texte lié. Utilise les variables AutoLengths ci-dessus (déclencheurs, arrondi, couleur).</em></p>

  <h4>Zonage :</h4>
     <p>macro vba run [ARES]EditZoningOptions <br><em>Ouvre l'interface des options de zonage (où configurer les variables ci-dessous).</em></p>
     <ul>
       <li><code>ARES_Zoning_Level</code> (défaut : vide) — niveau(x) source dont les éléments sont bufferisés (séparés par <code>|</code>). Vide = rien n'est traité.</li>
       <li><code>ARES_Zoning_Distance</code> (défaut : 2.0) — distance de buffer (unités maître) pour <code>RunZoning</code>.</li>
       <li><code>ARES_Zoning_Output_Level</code> (défaut : ARES_Zoning) — niveau où les zones générées sont écrites (aussi le niveau lu par Zone Export).</li>
       <li><code>ARES_Zoning_Output_Color</code> (défaut : 5) — index de couleur de sortie.</li>
       <li><code>ARES_Zoning_Output_Style</code> (défaut : 0) — style de ligne de sortie.</li>
       <li><code>ARES_Zoning_Output_Weight</code> (défaut : 4) — épaisseur de ligne de sortie.</li>
       <li><code>ARES_Zoning2_Distance</code> (défaut : 0.2) — distance de buffer pour <code>RunZoning2</code>.</li>
     </ul>
     <p>macro vba run [ARES]RunZoning <br><em>Génère des zones tampon autour des éléments des niveaux source : distance depuis ARES_Zoning_Distance (2.0 m), bouts arrondis, toutes les zones fusionnées en une région.</em></p>
     <p>macro vba run [ARES]RunZoning2 <br><em>Seconde passe plus serrée : distance depuis ARES_Zoning2_Distance (0.2 m), bouts plats (carrés), sous-zones d'un même élément fusionnées mais zones d'éléments différents non fusionnées.</em></p>

  <h4>Export de zone :</h4>
     <p>macro vba run [ARES]EditZoneExportOptions <br><em>Ouvre l'interface des options d'export de zone (où configurer les variables ci-dessous).</em></p>
     <ul>
       <li><code>ARES_Zoning_Output_Level</code> (défaut : ARES_Zoning) — niveau de zone dont les polygones servent de régions d'export (partagé avec la sortie du zonage).</li>
       <li><code>ARES_Zone_Export_Group_By</code> (défaut : Style) — clé de regroupement des lignes exportées : <code>Style</code>, <code>Level</code> ou <code>Color</code>.</li>
       <li><code>ARES_Zone_Export_Round</code> (défaut : 2) — décimales des longueurs exportées.</li>
       <li><code>ARES_Zone_Export_Use_Dialog</code> (défaut : True) — True = boîte de dialogue d'enregistrement ; False = chemin horodaté auto-généré à côté du fichier de dessin.</li>
       <li><code>ARES_Zone_Export_Sheet_Name</code> (défaut : Export) — nom de l'onglet dans le classeur de sortie.</li>
       <li><code>ARES_Zone_Export_Excel_Visible</code> (défaut : False) — True = ouvre le classeur dans Excel après export ; False = export silencieux.</li>
     </ul>
     <p>macro vba run [ARES]ExportLength <br><em>Calcule la longueur (totale ou partielle) de chaque élément située à l'intérieur des polygones de zone du niveau de zone, agrège selon la clé choisie, et écrit un résumé par groupe dans un nouveau classeur Excel (.xlsx).</em></p>

  <h4>Découpe de région :</h4>
     <p>macro vba run [ARES]SplitRegion <br><em>Coupe une région fermée (Shape / ComplexShape) en deux avec un seul datapoint sur son bord : la coupe part perpendiculairement à l'arête locale à travers l'intérieur. Les deux moitiés héritent du niveau + symbologie de l'originale.</em></p>
     <ul>
       <li><code>ARES_RegionSplit_Keep_Original</code> (défaut : False) — False = la région d'origine est supprimée après écriture des deux moitiés ; True = elle est conservée à côté.</li>
       <li><code>ARES_RegionSplit_Collinear_Tol</code> (défaut : 0.000001) — epsilon géométrique (seuil segment dégénéré / points coïncidents) ; pilote aussi la demi-largeur du couteau de coupe.</li>
       <li><code>ARES_RegionSplit_Stroke_Tol</code> (défaut : 0.01) — déviation chordale max lors de la densification d'un bord courbe en polyligne ; plus petit = coupe plus proche du radial sur les arcs.</li>
     </ul>

  <h4>Gestion des variables :</h4>
     <p>macro vba run [ARES]ResetARESVariables <br><em>Remet toutes les variables ARES à leurs valeurs par défaut.</em></p>
     <p>macro vba run [ARES]RemoveARESVariables <br><em>Supprime toutes les variables ARES.</em></p>

  <h4>Gestion de la configuration :</h4>
     <p>macro vba run [ARES]ExportARESConfig <br><em>Exporte la configuration ARES actuelle vers un fichier.</em></p>
     <p>macro vba run [ARES]ImportARESConfig <br><em>Importe une configuration ARES depuis un fichier.</em></p>
     <p>macro vba run [ARES]ShowARESConfigSummary <br><em>Affiche un résumé de la configuration actuelle.</em></p>

  <h4>Tests :</h4>
     <p>macro vba run [ARES]RunARESTests <br><em>Exécute tous les tests unitaires d'ARES.</em></p>
     <p>macro vba run [ARES]RunARESPerformanceTests <br><em>Exécute les tests de performance d'ARES.</em></p>
     <ul>
       <li><code>ARES_Unit_testing</code> (défaut : <em>I'm a ARES test unit variable</em>) — variable d'exemple utilisée par la suite de tests.</li>
     </ul>

  <h4>Documentation :</h4>
     <p>macro vba run [ARES]OpenARESWiki <br><em>Ouvre ce wiki ARES dans le navigateur par défaut.</em></p>

  <h4>Comportements automatiques (sans key-in) :</h4>
     <ul>
       <li><code>ARES_Bulk_Threshold</code> (défaut : 10) / <code>ARES_Bulk_Interval</code> (défaut : 1000 ms) — détection d'opérations en masse : si ce nombre d'événements de modification survient dans l'intervalle, ARES suspend automatiquement le suivi des modifications (performance lors des fusions/reprojections), puis reprend à l'inactivité.</li>
       <li><code>ARES_License_Recheck_Interval</code> (défaut : 3600 s, plage 60–86400) — fréquence de re-validation de la licence en arrière-plan ; les fonctionnalités s'arrêtent dans l'intervalle suivant une révocation.</li>
     </ul>
</details>
