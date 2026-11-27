# Excel (.xlsx)

Excel est une grille par nature. Le choix est de savoir si cette grille doit se voir ou non, selon le contexte.

- **Quadrillage** : masqué si le contenu se lit comme un document, visible si la feuille sert à saisir ou à comparer.
- **Bordures** : par défaut, les séparations se font par des espaces ou un fond teinté très léger. Un trait se justifie si la lecture l'exige.
- **Fusions de cellules** : pour créer des blocs (un titre sur plusieurs colonnes, une valeur clé sur deux lignes), quand la feuille est lue, pas quand elle est triée ou filtrée.
- **En-têtes** : leur style suit le contexte (couleur, police, casse). Un fond sombre n'est pas un défaut.
- **Chiffres** : police choisie selon le contexte (monospace pour un registre technique, sinon une police de texte), alignés à droite, séparateur de milliers.
- **Graphiques** : un seul graphique par feuille si la feuille est lue, couleurs et titre selon le contexte.
- **Feuille de lecture** en première position : un résumé en texte, sans données brutes.
- **Mise en forme conditionnelle** : un seul signal à la fois (par exemple un seuil dépassé), jamais en arc-en-ciel sauf si le sujet l'exige.

Contrôle : ouvrir le fichier en PDF via LibreOffice (`soffice --headless --convert-to pdf`) et vérifier que les feuilles restent lisibles.
