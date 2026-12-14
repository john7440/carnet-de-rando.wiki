# Accessibilité et interface

**Français** · [English](Accessibility-and-Interface)

## Accessibilité

- **0 violation axe** sur l'accueil et sur la page d'itinéraire, 100 en accessibilité dans Lighthouse sur toutes les pages mesurées
- **Contrastes WCAG 2.2 AA** : textes, bordures de champs (3:1 au moins) et textes d'accent vérifiés sur chaque fond
- **Clavier** : lien d'évitement vers le contenu, focus visible partout, profil d'altitude parcourable aux flèches
- **Lecteurs d'écran** : texte alternatif pour la carte et les profils, tableau des repères de chaque étape, frise de préparation annoncée étape par étape, avertissement de saison annoncé dès qu'on change la date
- **Animations réduites** quand le système le demande
- **Après navigation**, le focus passe au contenu de la nouvelle vue

## Couleurs des jours

Chaque jour a sa couleur, sur la carte, le profil et la carte de l'étape. L'ordre (orange, bleu, vert, magenta, ocre) a été validé pour la luminosité, la saturation et les principaux daltonismes. La couleur n'est jamais seule : le numéro du jour figure sur la carte et dans la légende

## Typographie française

- Espace insécable devant « : ; ! ? » et à l'intérieur des guillemets « », pour qu'aucun signe ne passe seul à la ligne ; appliquée aux textes de l'interface et, à l'affichage, aux textes rédigés par le modèle (y compris les sorties enregistrées avant la correction)
- Nombres au format français : « 12,9 km », « 1 045 m »
- Pas de point final sur les lignes isolées (titres, puces, boutons)

## Interface

- Accueil en bandeaux pleine largeur : formulaire, massifs à explorer, fonctionnement en trois étapes, sorties enregistrées
- Champs et boutons à la même hauteur, liste déroulante redessinée comme le champ date
- Photos réalistes (Wikimedia Commons, créditées) ; si une photo ne charge pas, un paysage de crêtes est dessiné en code dans sa palette
- Version imprimable : étapes, profils, météo et listes, sans la carte ni les boutons

[[images/formulaire.webp|alt=Formulaire avec l'avertissement « Sortie en hiver » affiché sous les champs]]
