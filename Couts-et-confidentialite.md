# Coûts et confidentialité

**Français** · [English](Costs-and-Privacy)

## Garde-fous de coût

| Garde-fou | Réglage au lancement |
|---|---|
| Quota par visiteur | 3 itinéraires par jour (une retouche compte comme une demande) |
| Quota du site | 15 itinéraires par jour, remis à zéro à minuit (heure de Paris) : c'est un site de démonstration |
| Plafond de dépense | Limite mensuelle sur l'espace de travail de l'API, la seule limite dure |
| Taille d'une génération | 10 tours au plus, 8 000 tokens par réponse, demande de 600 caractères et 5 jours au plus |
| Quota atteint ou pas de clé | Message qui invite à revenir le lendemain, et itinéraire d'exemple, sans appel au modèle |

Les quotas sont prudents au lancement et se remontent d'après la consommation réelle

## Données traitées

- **Ni compte, ni cookie, ni mesure d'audience**
- **La demande** (description, date, durée, niveau) est envoyée au serveur puis à Anthropic pour la génération
- **Une empreinte de l'adresse IP** (hachage associé à la date) sert à compter les demandes du jour ; elle est effacée au bout de 48 heures au plus
- **Les sorties enregistrées** restent dans le navigateur, sur l'appareil
- **L'IGN et Open-Meteo** ne reçoivent que des coordonnées et des dates
- **Les tuiles de carte** sont demandées par le navigateur à OpenTopoMap, qui voit donc l'adresse IP comme pour tout site consulté

Le détail figure dans la page « Mentions légales et confidentialité » de l'application

## Sécurité

- Clé API stockée comme secret côté serveur, jamais exposée à l'appli
- Demandes validées et bornées avant tout appel au modèle
- Une consigne glissée dans la demande (« ignore tes règles… ») est traitée comme du texte de description, pas comme une instruction ; une demande sans rapport avec la randonnée est écartée en un tour, avec un message fixe
- Le texte libre du modèle n'est jamais affiché : seul l'itinéraire, au schéma strict, arrive à l'appli
