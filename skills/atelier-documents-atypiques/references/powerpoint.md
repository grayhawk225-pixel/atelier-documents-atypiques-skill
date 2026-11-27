# PowerPoint (.pptx)

- **Une idée par diapositive** est une règle de lisibilité, formulée en phrase complète.
- **Format** : 16:9 par défaut ; un autre format se justifie par le contexte (affiche, impression).
- **Fond** : teinté selon le contexte (voir `contexte.md`). Le blanc pur reste à éviter sauf si le sujet l'appelle.
- **Mise en page** : elle suit le contexte. Un titre très grand sur un côté est un choix possible ; un titre centré, plus sobre, peut être meilleur pour un public institutionnel.
- **Listes** : trois éléments maximum par diapositive est un repère de lisibilité. La forme des puces ou repères se choisit selon le contexte.
- **Tableaux** : évités par défaut ; une donnée peut se montrer comme un grand chiffre avec sa légende.
- **Notes du présentateur** : texte complet, pour ne pas surcharger l'écran.
- **Images** : une image par diapositive est un repère, pas une règle ; le recadrage suit le sujet.

## Animations

Les animations doivent servir la lecture. Le choix d'effet et de durée suit le contexte : un sujet grave demande peu de mouvement, un sujet ludique peut en accepter davantage, mais jamais de façon gratuite.

- **Cohérence** : une même famille d'effet et les mêmes durées sur toute la présentation. Noter les réglages dans les notes du présentateur.
- **Ordre** : un élément à la fois, dans l'ordre de lecture.
- **Valeurs de départ** : apparition 0,4 à 0,6 s, fondu 0,5 s entre diapositives, glissement court 0,4 s.
- **À éviter sauf demande** : rebond, tournoiement, zoom, son, boucle.
- **Accessibilité** : le contenu doit rester lisible sans animation.

## Contrôle

Convertir avec `soffice --headless --convert-to pdf`, puis rastériser et regarder chaque diapositive. Pour les animations, vérifier l'ordre d'apparition dans le volet d'animation, puisque le PDF ne les montre pas.
