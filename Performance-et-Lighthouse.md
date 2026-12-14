# Performance et Lighthouse

**Français** · [English](Performance-and-Lighthouse)

## Résultats

Mesures du 9 décembre 2026, Lighthouse 13.7, sur la version de production servie avec compression (brotli) comme en ligne. Mobile : Moto G Power simulé, 4G lente, processeur ralenti 4 fois

Scores dans l'ordre : performance · accessibilité · bonnes pratiques · référencement

| Page | Mobile | Ordinateur |
|---|---|---|
| Accueil | 100 · 100 · 100 · 100 | 100 · 100 · 100 · 100 |
| Mentions légales | 100 · 100 · 100 · 100 | 100 · 100 · 100 · 100 |
| Accueil avec une sortie enregistrée | 100 · 100 · 100 · 100 | 100 · 100 · 100 · 100 |
| Ouverture d'une sortie (performance, bonnes pratiques) | 83 à 90 · 95 | 100 · 100 |
| Itinéraire affiché (accessibilité, bonnes pratiques, référencement) | 100 · 100 · 100 | 100 · 100 · 100 |

| Indicateur, accueil | Mobile | Ordinateur |
|---|---|---|
| Premier affichage (FCP) | 0,8 s | 0,2 s |
| Plus grand élément affiché (LCP) | 1,8 s | 0,5 s |
| Temps de blocage (TBT) | 0 ms | 30 ms |
| Décalage de mise en page (CLS) | 0 | 0 |

### Parcours de la page d'itinéraire

La page d'itinéraire n'a pas d'adresse propre : on y arrive en ouvrant une sortie. Elle est donc mesurée par un parcours Lighthouse en trois temps : chargement de l'accueil avec une sortie enregistrée, clic sur la sortie, état de la page affichée

**Mobile**

[[images/lighthouse-mobile.webp|alt=Parcours Lighthouse sur mobile : 100 partout au chargement, 16 audits sur 19 à l'ouverture, tous les audits d'accessibilité réussis]]

**Ordinateur**

[[images/lighthouse-ordinateur.webp|alt=Parcours Lighthouse sur ordinateur : 100 partout au chargement, 21 audits sur 23 à l'ouverture, tous les audits d'accessibilité réussis]]

## Ce que les mesures ont fait corriger

| Constat | Correction | Effet |
|---|---|---|
| Référencement à 92 : `robots.txt` absent, la page d'accueil servie à sa place | Fichier `robots.txt` ajouté | 92 → 100 |
| Formulaire de l'accueil décalé au chargement de la police (ordinateur) | Police préchargée depuis le HTML | CLS 0,14 → 0 |
| Photo d'en-tête repérée seulement après le JavaScript (mobile) | Photo préchargée depuis le HTML, version 1 200 px pour les petits écrans | LCP 3,4 s → 1,8 s |
| Vignettes des massifs en 960 px pour 385 px affichés | Version 480 px, le navigateur choisit selon l'écran | 57-159 Ko → 18-50 Ko par vignette |
| ~150 tuiles téléchargées pendant l'ouverture d'une sortie (carte hors réseau) | Téléchargement lancé après l'affichage, page au calme | 147 → 6 requêtes de tuiles à l'ouverture |
| Nombres au format anglais (« 12.9 km ») | Format français | « 12,9 km », « 1 045 m » |

## Ce qui reste, et pourquoi

- **Ouverture d'une sortie sur mobile, 83 à 90** : le profil CPU montre que la carte Leaflet, à sa création, force le calcul de la mise en page de toute la page (~200 ms sur le téléphone simulé). Lancer la carte après le premier affichage n'a rien changé de mesurable, la piste a été abandonnée. Sur ordinateur, l'ouverture est à 100
- **Bonnes pratiques à 95 à l'ouverture sur mobile** : les tuiles OpenTopoMap n'existent qu'en 256 px, sans version haute densité ; c'est le fond de carte, pas l'appli
- **Les écarts d'un passage à l'autre** : sur mobile simulé, le temps de blocage varie de 270 à 390 ms entre trois passages identiques ; d'où une fourchette plutôt qu'un chiffre

## Poids

- Accueil : 82 Ko de JavaScript compressé
- La page d'itinéraire (avec Leaflet) est dans un fichier à part, 53 Ko compressés, préchargé quand le navigateur est inactif
- Photos en WebP, en deux tailles ; police variable unique (DM Sans)
