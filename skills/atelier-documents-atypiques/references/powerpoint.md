# PowerPoint (.pptx)

- **Une idée par diapositive**, formulée en phrase complète.
- **Format** : 16:9, fond teinté tiré du contexte (voir `contexte.md`), jamais blanc pur ni modèle d'entreprise.
- **Mise en page** : titre en très grand, sur la moitié de la largeur. Le reste est vide ou occupé par un seul élément (un chiffre, une citation, un schéma).
- **Pas de liste à puces** : trois éléments maximum, chacun sur sa ligne, avec un repère propre.
- **Pas de tableau** : une donnée se montre comme un grand chiffre avec sa légende.
- **Notes du présentateur** : texte complet, pour ne pas surcharger l'écran.
- **Images** : une seule image par diapositive, recadrée en carré ou en bande horizontale.

## Animations

Les animations doivent servir la lecture, pas la décoration. Une seule famille d'effet par présentation.

- **Apparition** : un élément à la fois, dans l'ordre de lecture. Durée 0,4 s à 0,6 s.
- **Fondu** : pour passer d'une diapositive à l'autre. Durée 0,5 s. Pas d'autre transition.
- **Mouvement** : un glissement court (0,4 s), seulement pour faire venir un chiffre ou un titre depuis la marge.
- **Interdit** : rebond, tournoiement, zoom, son, animation en boucle.
- **Cohérence** : mêmes durées et mêmes courbes sur toute la présentation. Noter les réglages dans les notes du présentateur.
- **Accessibilité** : si l'animation est gênante, la désactiver pour le public ; le contenu doit rester lisible sans elle.

## Contrôle

Convertir avec `soffice --headless --convert-to pdf`, puis rastériser et regarder chaque diapositive. Pour les animations, vérifier l'ordre d'apparition dans le volet d'animation, puisque le PDF ne les montre pas.
