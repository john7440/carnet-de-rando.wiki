# Hors réseau

**Français** · [English](Offline-Use)

En montagne, le réseau manque souvent là où on en a besoin. L'application est pensée pour être préparée en ligne et consultée sans connexion

## Ce qui reste disponible sans réseau

| Élément | Comment |
|---|---|
| L'application elle-même | Appli installable : ses fichiers sont gardés par le service worker |
| Les sorties enregistrées | Stockées sur l'appareil (30 au plus), jamais envoyées au serveur |
| Les profils, la météo relevée, les conseils | Font partie de la sortie enregistrée |
| La carte le long du tracé | Tuiles chargées à l'enregistrement, gardées 90 jours |

## La carte hors réseau

- À l'enregistrement d'une sortie, l'appli calcule les tuiles qui couvrent un couloir autour du tracé, du zoom 11 (vue d'ensemble) au zoom 16 (détail des sentiers)
- **300 tuiles au plus** par sortie : OpenTopoMap est un service bénévole, le volume est volontairement limité ; les zooms les plus fins s'arrêtent avant la limite
- Téléchargement lancé après l'affichage de la sortie, 4 tuiles à la fois, pour ne pas ralentir l'ouverture
- Les tuiles déjà en cache ne repartent pas sur le réseau ; un indicateur affiche la progression puis « Carte disponible hors réseau ✓ »

## Export GPX

Pour une appli GPS ou une montre : un tracé par jour, avec les altitudes du profil, et les repères de l'étape en points. Export de toute la sortie ou d'un seul jour

## Version imprimable

Un carnet papier : étapes, profils, météo, matériel et avertissements. La carte en ligne est retirée de l'impression, au profit du GPX ou d'une carte IGN papier
