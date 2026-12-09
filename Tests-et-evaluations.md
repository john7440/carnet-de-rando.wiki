# Tests et évaluations

Deux niveaux : des tests unitaires rapides et gratuits, lancés à chaque déploiement, et des scénarios de génération réels, payants, lancés à la demande quand les consignes changent

## 48 tests unitaires (Vitest)

| Domaine | Ce qui est vérifié |
|---|---|
| Géométrie | Distances, cumul, rééchantillonnage à pas régulier, simplification, position des repères sur le tracé |
| Mesure des étapes | Tracé IGN suivi et montée comptée sur les altitudes IGN ; détour par la route écarté ; repli en lignes droites ; repli des altitudes sur Open-Meteo ; bruit de moins de 3 m ignoré. Les services externes sont simulés |
| Hébergements | Filtre par type, tri par distance, rayon respecté, message quand rien n'est trouvé |
| Demandes reçues | Demande correcte acceptée ; texte trop court ou trop long, date, durée et niveau invalides refusés ; retouche bornée et nettoyée |
| Textes du modèle | Reste de balisage d'outil coupé, texte ordinaire laissé intact |
| Appli | Saison du formulaire, export GPX (un tracé par jour, altitudes, échappement XML), tuiles hors réseau (limite, sous-domaines, doublons), typographie française |

## 5 scénarios de génération

Chaque scénario lance une vraie génération, puis vérifie le résultat **par du code**, pas à l'œil :

| Scénario | Vérifications propres |
|---|---|
| Deux jours dans le Beaufortain, nuit au bord d'un lac | Refuge gardé, lac à moins d'1 km ou annoncé |
| Trois jours en refuges gardés en Vanoise | Refuges gardés uniquement, pour les deux nuits |
| Deux jours en autonomie dans le Vercors, nuit en cabane | Cabane non gardée, avertissement en tête, duvet et réchaud dans le sac |
| Deux jours dans les Écrins en janvier | Avertissement hors saison en premier, bulletin d'avalanche, nuit sous 2 000 m |
| Une journée tranquille face au Mont-Blanc, débutant | Limites du niveau débutant |

Vérifications communes : nombre de jours, tous les points dans le massif, montée et durée dans les limites du niveau (+10 %), hébergements présents dans refuges.info, arrivée à moins de 500 m du refuge, pas de nuit le dernier jour

Un garde-fou empêche de lancer ces scénarios par erreur : ils ne tournent que par la commande prévue pour eux

## Ce que les scénarios ont permis de corriger

- **Une nuit à 2 700 m en janvier** : le scénario des Écrins passait les vérifications de l'époque mais retenait le refuge du Pelvoux. La vérification d'altitude a été ajoutée, puis la consigne d'hiver réécrite (tout sous ~2 000 m, contrôlé avec les altitudes renvoyées par les outils). Résultat : un gîte d'étape à 1 530 m en Vallouise
- **Un test trop strict** : le contrôle « au bord d'un lac » exigeait que le lac soit un point du tracé, alors que le refuge était bien annoncé au bord du lac. Le contrôle accepte maintenant les deux
- **Une zone trop étroite** : la zone des Écrins s'arrêtait avant la Vallouise, qui en fait partie. Le test a été corrigé, pas la génération

Une génération de scénario coûte environ 8 tours, 10 000 tokens écrits en cache, 50 000 relus et 5 000 générés
