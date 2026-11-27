# Word (.docx)

Méthode de base : skill docx officiel d'Anthropics (script docx-js ou python-docx). Règles reprises :

- Chaque niveau de titre est stylé : police, taille, espace avant et après, « garder avec le suivant » activé.
- Saut de page dans un paragraphe, jamais en texte nu.
- Listes par numérotation native, jamais un caractère tapé à la main.
- Aucun caractère de retour à la ligne dans un texte.
- Retirer les entrées de dossier du zip avant livraison : `zip -d fichier.docx '*/'`.

Règles propres à ce style :

- **Pas de tableau.** Une donnée répétée devient une fiche : un titre court, puis les lignes « Clé — valeur » sur taquets de tabulation à droite, avec un point de conduite (leader).
- **Notes en marge** : ne pas utiliser une section à deux colonnes sur plusieurs pages, car le corps reflue dans la colonne de marge. Placer la marge par un retrait gauche fixe (environ 48 mm) sur chaque paragraphe, et y mettre les numéros de planche et les légendes. Pour le numéro de planche, un cadre positionné (`w:framePr`) évite les collisions avec le corps.
- **Largeur utile** : avec une marge de 30 %, la colonne de texte fait environ 114 mm. Pour les commandes longues, couper la ligne après un espace ou un tiret, plutôt que de réduire la police.
- **Titres** : le grand chiffre de planche en Playfair Display ou Fraunces, 48 pt. Le titre de section à côté, en 20 pt.
- **Fond** : teinte chaude appliquée à la page entière, via une forme d'arrière-plan ou la couleur de page.
- **Séparateurs** : un filet fin (0,5 pt) sous le titre de section, jamais une ligne de tableau.
- **Citations ou encadrés** : un bloc avec filet gauche épais de la couleur d'accent, texte en italique.

Contrôle : convertir en PDF avec `soffice --headless --convert-to pdf`, rastériser avec `pdftoppm -jpeg -r 100`, regarder chaque page.
