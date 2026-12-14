# Carnet de rando · wiki technique

**Français** · [English](English)

Planificateur de randonnées dans les Alpes françaises, propulsé par Claude. On décrit sa sortie en une phrase, l'assistant choisit les étapes et les refuges, relève la météo au point haut et trace chaque jour sur les sentiers de l'IGN

Ce wiki explique comment l'application est construite et vérifiée. Le code source est privé : les pages décrivent les choix et les mesures, sans le reproduire

## Sommaire

| Page | Ce qu'on y trouve |
|---|---|
| [Architecture](Architecture) | Les briques, le trajet d'une demande, l'hébergement |
| [Assistant et outils](Assistant-et-outils) | Comment Claude prépare un itinéraire avec des outils, et ce qu'on lui interdit |
| [Tracés et mesures](Traces-et-mesures) | Itinéraire piéton IGN, altitudes, dénivelés, durée, météo au point haut |
| [Tests et évaluations](Tests-et-evaluations) | 57 tests unitaires, 8 scénarios de génération, ce qu'ils ont permis de corriger |
| [Performance et Lighthouse](Performance-et-Lighthouse) | Scores, méthode de mesure, corrections apportées |
| [Accessibilité et interface](Accessibilite-et-interface) | WCAG 2.2 AA, clavier, couleurs des jours, typographie française |
| [Hors réseau](Hors-reseau) | Appli installable, sorties enregistrées, carte sans connexion, GPX, impression |
| [Coûts et confidentialité](Couts-et-confidentialite) | Quotas, plafond de dépense, données traitées |

## En bref

- **Le modèle décide, les outils mesurent** : Claude choisit le parcours et rédige les conseils ; chaque chiffre affiché est recalculé par le serveur à partir des données de l'IGN et d'Open-Meteo
- **Stack** : React 19 et Leaflet côté appli, Cloudflare Workers côté serveur, Claude Haiku avec des outils exécutés par le serveur
- **Qualité mesurée** : Lighthouse à 100 dans les quatre catégories sur l'accueil (mobile et ordinateur), 0 violation axe, scénarios de génération vérifiés par du code

[[images/itineraire.webp|alt=Page d'itinéraire : bandeau, totaux, carte des deux jours et profil d'altitude]]
