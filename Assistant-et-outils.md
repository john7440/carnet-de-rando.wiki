# Assistant et outils

**Français** · [English](Assistant-and-Tools)

## Principe

Claude ne connaît ni les sentiers à jour, ni les refuges ouverts, ni la météo de la semaine prochaine. On ne lui demande donc pas de s'en souvenir : il prépare l'itinéraire en appelant des outils exécutés par le serveur, et ses réponses ne sont que des décisions (quelle zone, quel refuge, quels points de passage) et du texte de conseil

## Les six outils

| Outil | Source | Ce qu'il renvoie |
|---|---|---|
| `geocode` | Géoplateforme IGN | Lieux correspondant à un nom, avec leur type (village, col, lac, sommet…) |
| `find_refuges` | Copie locale de refuges.info (1 746 hébergements des Alpes) | Hébergements proches d'un point, filtrés par type, avec distance, altitude et nombre de places |
| `get_weather` | Open-Meteo | Prévision jour par jour sur la zone, jusqu'à 16 jours ; au-delà, un message demande d'en tenir compte |
| `route_stats` | Itinéraire piéton et altitudes IGN | Distance sur sentier, dénivelés, durée, altitudes mini et maxi, et si l'étape suit bien des chemins |
| `submit_itinerary` | — | Rend l'itinéraire final, validé par un schéma JSON strict |
| `reject_request` | — | Écarte une demande dont on ne peut pas tirer de randonnée : hors sujet, ou hors des Alpes françaises |

## Les consignes, en résumé

- **Tout vient des outils** : coordonnées, noms d'hébergements, distances et dénivelés sont repris des résultats, jamais inventés
- **Limites du niveau** : débutant ~700 m de montée et ~5 h par jour, moyen ~1 100 m et ~6 h, confirmé ~1 500 m et ~8 h ; une étape qui dépasse de plus de 10 % est raccourcie avant d'être rendue
- **Randonnée uniquement** : ni glacier, ni escalade, ni passage qui demande corde ou crampons
- **Hébergements** : refuge gardé en priorité ; gîte d'étape en vallée ; cabane non gardée seulement si la demande parle d'autonomie, avec l'avertissement et le matériel qui vont avec
- **Cadre de la nuit vérifié** : « au bord d'un lac » se contrôle avec les outils (lac géocodé, refuge à moins d'1 km), pas avec le nom du refuge
- **Demandes hors sujet** : une question sans rapport, une consigne adressée à l'assistant ou une sortie hors des Alpes françaises est écartée dès le premier tour ; une demande vague ou une envie proche (raquettes, bivouac, sommet trop engagé) reçoit la randonnée qui s'en approche le plus
- **Saison** : de novembre à avril, tout l'itinéraire reste sous ~2 000 m, nuits comprises, avec l'avertissement hors saison en premier et le rappel du bulletin d'avalanche

## La boucle

- Jusqu'à 10 allers-retours avec les outils, en pratique 4 à 8
- Les étapes d'une même sortie sont mesurées dans le même tour, en parallèle
- Si le modèle répond en texte au lieu de rendre l'itinéraire, il est relancé une fois vers `submit_itinerary`
- L'itinéraire rendu est contrôlé : mauvais nombre de jours, soir sans hébergement ou nuit le dernier jour, il est renvoyé une fois au modèle avec la correction à faire
- Une demande écartée arrête tout en un tour ; le visiteur lit un message fixe choisi par le serveur, jamais un texte du modèle, si bien que le site ne peut pas servir de chatbot
- Les textes rendus sont nettoyés d'un éventuel reste de balisage d'outil

## Coût

- **Modèle rapide** : Claude Haiku, effort de réflexion moyen, 8 000 tokens au plus par réponse
- **Cache des consignes et des outils** : de deux tiers à 85 % des tokens d'entrée sont relus depuis le cache selon la longueur de la génération, au lieu d'être refacturés à chaque tour
- **Une génération type** : environ 10 000 tokens écrits en cache, 30 000 à 50 000 relus, 5 000 générés

## Ce que le serveur refait après le modèle

L'itinéraire rendu par Claude est complété par des données calculées, jamais recopiées : tracé sur les chemins, profil d'altitude, distances, dénivelés et durées recalés sur ce tracé, prévision du jour au point haut. Voir [Tracés et mesures](Traces-et-mesures)

[[images/ajuster.webp|alt=Carte « Ajuster cet itinéraire » : plus court, moins de dénivelé, un autre refuge, un jour de plus ou de moins]]
