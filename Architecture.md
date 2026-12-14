# Architecture

**Français** · [English](Architecture-English)

## Les briques

| Partie | Technologie | Rôle |
|---|---|---|
| Appli | React 19, TypeScript, Vite | Formulaire, suivi de la préparation, itinéraire, sorties enregistrées |
| Carte | Leaflet, fond OpenTopoMap | Tracés des jours, repères, survol lié au profil d'altitude |
| Appli installable | Service worker (Workbox) | Appli et tuiles de carte disponibles hors réseau |
| Serveur | Cloudflare Workers | Validation, quotas, boucle d'outils avec Claude, calculs finaux |
| Modèle | Claude Haiku (API Anthropic) | Choix des étapes et des hébergements, rédaction des conseils |
| Données | IGN Géoplateforme, refuges.info, Open-Meteo | Lieux, chemins, altitudes, hébergements, prévisions |
| Compteurs | Cloudflare KV | Quotas journaliers par visiteur et pour le site |

## Le trajet d'une demande

```mermaid
sequenceDiagram
    participant A as Appli
    participant S as Serveur (Worker)
    participant C as Claude
    participant O as Outils (IGN, refuges, Open-Meteo)
    A->>S: POST /api/plan (demande, date, durée, niveau)
    S->>S: validation et quotas
    loop jusqu'à 10 tours
        S->>C: consignes, outils, échanges précédents
        C-->>S: appels d'outils
        S->>O: géocodage, refuges, météo, mesure des étapes
        O-->>S: résultats
        S-->>A: étape en cours (« Je cherche les refuges à proximité »)
    end
    C-->>S: submit_itinerary (schéma JSON strict)
    S->>O: tracé, profil et météo de chaque jour, recalculés
    S-->>A: itinéraire complet
```

La réponse arrive en flux (une ligne JSON par événement) : l'appli affiche une frise de préparation qui avance à chaque outil appelé, puis l'itinéraire. Une demande peut être annulée en cours de route

## Ce que le serveur garde pour lui

- **La clé API** : enregistrée comme secret Cloudflare, jamais envoyée à l'appli
- **Les consignes du modèle** : elles restent côté serveur ; la demande de l'utilisateur est traitée comme une description de sortie, et toute consigne qu'elle contiendrait est ignorée
- **Les calculs** : distances, dénivelés, durées, altitudes et prévisions affichés viennent du serveur, pas du texte du modèle

## Retoucher un itinéraire

« Plus court », « un autre refuge », « un jour de plus »… L'appli renvoie un résumé de l'itinéraire actuel (étapes, points, nuits, chiffres) avec la modification voulue. Le serveur borne ce résumé (5 jours, 6 points par étape, 300 caractères de modification, coordonnées vérifiées) et demande au modèle de garder ce qui convient : il évite ainsi de refaire toutes les recherches

## Hébergement et mise en ligne

- Appli statique et serveur dans le même Worker Cloudflare : les fichiers sont servis directement, seules les routes `/api/*` passent par le code
- Un script de déploiement crée le stockage des quotas au premier passage, lance les tests, construit et déploie ; un second retire l'adresse publique sans rien supprimer
- Sans clé API, le site répond en mode démo avec un itinéraire d'exemple : utile pour une démonstration sans coût
