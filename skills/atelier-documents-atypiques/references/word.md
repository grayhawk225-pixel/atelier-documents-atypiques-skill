# Word (.docx)

Méthode technique : skill docx officiel d'Anthropics (script docx-js ou python-docx). Ces règles sont techniques, elles ne dépendent pas du style :

- Chaque niveau de titre est stylé : police, taille, espace avant et après, « garder avec le suivant » activé.
- Saut de page dans un paragraphe, jamais en texte nu.
- Listes par numérotation native, jamais un caractère tapé à la main.
- Aucun caractère de retour à la ligne dans un texte.
- Retirer les entrées de dossier du zip avant livraison : `zip -d fichier.docx '*/'`.

Choix relatifs au contexte (valeurs d'exemple, à décider pour chaque document) :

- **Tableaux** : évités par défaut. Une donnée répétée peut devenir une fiche (titre court, puis lignes « Clé — valeur » sur taquets de tabulation, avec un point de conduite). Un tableau reste permis si le contenu l'exige ou si la demande le demande.
- **Marge latérale** : une colonne de notes ou de repères n'est utile que pour un document consulté par endroits. Si elle est utilisée, elle se fait par un retrait gauche fixe sur chaque paragraphe, car une section à deux colonnes reflue mal sur plusieurs pages. Un cadre positionné (`w:framePr`) peut porter un repère sans collision.
- **Largeur utile** : elle dépend de la marge choisie. Pour les commandes longues, couper proprement après un espace ou un tiret plutôt que de réduire la police.
- **Titres** : taille et police selon le contexte (voir `contexte.md`). Un grand repère numéroté est un choix, pas une règle.
- **Fond** : couleur de page ou forme d'arrière-plan, seulement si le contexte le justifie.
- **Séparateurs** : un filet fin sous le titre est un choix possible, jamais une ligne de tableau.
- **Citations ou encadrés** : un bloc avec filet gauche de la couleur d'accent, texte en italique.

Contrôle : convertir en PDF avec `soffice --headless --convert-to pdf`, rastériser avec `pdftoppm -jpeg -r 100`, regarder chaque page.
