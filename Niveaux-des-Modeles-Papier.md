# Niveaux des modèles papier

Active l'**affichage global** de tous les niveaux de chaque **modèle de type Papier** du fichier de dessin actif dont le nom correspond à un motif — par défaut, tout modèle dont le nom contient `Folio`. Rien d'autre n'est touché sur les niveaux : les niveaux gelés restent gelés, l'affichage par vue n'est pas modifié, et aucun modèle n'est ouvert ni rendu actif.

## Commande

### ActivateSheetLevels

```
macro vba run [ARES]ActivateSheetLevels
```

Parcourt les modèles du fichier de dessin actif, retient les modèles **Papier** dont le nom correspond à `ARES_Sheet_Levels_Model_Name`, et passe chacun de leurs niveaux en affiché. Les modèles de conception et de dessin sont ignorés quel que soit leur nom, et le modèle actif n'est jamais changé. La barre de statut indique combien de modèles papier ont été traités et combien de niveaux ont réellement été activés. Si au moins un niveau a changé, les vues ouvertes sont rafraîchies pour que le résultat soit visible immédiatement.

Un niveau **gelé**, ou décoché dans la **vue** propre au modèle papier, reste invisible — ce sont deux autres interrupteurs, que cette commande ne touche pas. Ce qu'elle active, c'est l'**affichage global**, l'interrupteur propre au niveau dans le gestionnaire de niveaux.

Un motif vide ne fait strictement rien — il n'est jamais interprété comme « tous les modèles » — et le signale dans la barre de statut ; une valeur ne contenant que des séparateurs `\|` et des espaces compte comme vide. Un modèle papier en lecture seule (fichier ou modèle verrouillé) est ignoré et signalé, jamais écrit.

## Variables de configuration

| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_Sheet_Levels_Model_Name` | `*Folio*` | Nom(s) de modèle papier dont les niveaux sont affichés. Insensible à la casse, jokers `*` et `?`, plusieurs alternatives séparées par `\|` (les espaces autour d'un séparateur sont ignorés). Le motif est comparé au nom ENTIER : `Folio` seul ne correspondrait qu'à un modèle nommé exactement `Folio` — écrivez `*Folio*` pour « contient ». `[` et `]` ne sont pas gérés dans un motif. Vide = rien n'est traité. |
