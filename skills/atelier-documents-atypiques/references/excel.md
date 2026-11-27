# Excel (.xlsx)

Excel reste une grille par nature. On ne cache pas la grille : on la rend invisible à l'œil sans la supprimer.

- **Quadrillage désactivé** : vue « Affichage normal » sans lignes de grille.
- **Pas de bordure de tableau.** Les séparations sont faites par des espaces (colonnes vides étroites de 2 à 3 caractères) et par un fond teinté alterné très léger, jamais par des traits.
- **Fusions de cellules** pour créer des blocs : un titre sur trois colonnes, une valeur clé sur deux lignes.
- **En-têtes** : pas de fond sombre. Texte en capitales espacées, couleur d'accent, police de titre.
- **Chiffres** : police monospace (JetBrains Mono ou IBM Plex Mono), alignés à droite, séparateur de milliers.
- **Graphiques** : un seul graphique par feuille, sans légende de quadrillage, couleurs de la palette, titre en police de titre.
- **Feuille « Lecture »** en première position : un résumé en texte, sans données brutes.
- **Mise en forme conditionnelle** : utilisée pour un seul signal (par exemple un chiffre qui dépasse un seuil), jamais en arc-en-ciel.

Contrôle : ouvrir le fichier en PDF via LibreOffice (`soffice --headless --convert-to pdf`) et vérifier que les feuilles restent lisibles sans quadrillage.
