# Tracés et mesures

**Français** · [English](Routes-and-Measurements)

Chaque chiffre affiché (distance, montée, descente, durée, point haut, température) est calculé par le serveur. Le modèle propose les points de passage ; la mesure, elle, ne dépend pas de lui

## Le tracé

1. Les points de l'étape (départ, 1 à 4 points de passage, arrivée) sont reliés par le **calcul d'itinéraire piéton de l'IGN**
2. Si le tracé obtenu fait plus de **trois fois la ligne droite**, c'est qu'il passe par la route : l'étape revient à une estimation prudente (lignes droites × 1,3) et la carte le signale
3. Les points de passage à moins de 50 m du précédent ou de l'arrivée sont retirés, pour éviter les allers-retours artificiels
4. Le tracé est simplifié (tolérance de 8 m) pour rester léger sans perdre les lacets

## Altitudes et dénivelés

- Altitudes **IGN RGE ALTI** le long du tracé, avec repli sur Open-Meteo si le service ne répond pas
- Un écart n'est compté qu'au-delà de **3 m** (hystérésis) : le bruit du terrain ne gonfle pas le dénivelé
- Le profil est rééchantillonné à pas régulier (200 points au plus) pour le graphique et l'export GPX

## Durée

Méthode suisse simplifiée : 4 km/h à plat, 300 m/h en montée, 500 m/h en descente. C'est une durée de marche, sans les pauses

## Météo

La prévision du jour est relevée au **point haut de l'étape**, là où il fait le plus froid et le plus venteux : températures, précipitations et leur probabilité, vent. Au-delà de 16 jours, l'étape indique que la prévision sera disponible plus tard

## Le profil d'altitude

- Graphique SVG dessiné à la main, une couleur par jour
- Survol ou flèches du clavier : altitude et kilomètre du point, et le même point sur la carte
- Repères de l'étape (cols, lacs, refuges) placés sur la courbe, et leur tableau pour les lecteurs d'écran

[[images/etape.webp|alt=Carte d'une étape : profil d'altitude survolé au km 7 et bloc météo avec grains de neige et gel possible]]
