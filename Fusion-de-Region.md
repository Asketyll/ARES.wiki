# Fusion de région

Fusionne deux régions fermées (Shape / ComplexShape), sélectionnées par deux clics successifs, en une seule région via une union géométrique. Le résultat fusionné hérite du niveau et de la symbologie de la PREMIÈRE région cliquée.

## Commande

### MergeRegion

```
macro vba run [ARES]MergeRegion
```

Démarre la fusion interactive : cliquez sur une première région, puis sur une seconde région, pour les fusionner. La commande se réarme pour la paire suivante ; faites un reset pour terminer.

Si les deux régions ne se chevauchent pas ou ne se touchent pas, la fusion est refusée (un message de statut le signale) — les deux régions d'origine restent intactes. Seules les régions qui fusionnent réellement en un seul contour visuel sont fusionnées.

## Variables de configuration

| Variable | Défaut | Rôle |
|----------|--------|------|
| `ARES_RegionMerge_Keep_Originals` | False | False = supprime les deux régions d'origine après écriture du résultat fusionné ; True = les conserve à côté. |
