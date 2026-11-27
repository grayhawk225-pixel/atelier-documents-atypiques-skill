---
name: atelier-documents-atypiques
description: Create distinctive, well-organised documents in Word (.docx), Excel (.xlsx), PowerPoint (.pptx) and PDF whose style is derived from the topic, the content and the requester's requirements, avoiding generic corporate templates and default palettes. No tables by default. Built on the anti-convergence method of tactile-atelier-web, adapted to paper, sheets, slides and print. Use when the user wants a memorable, context-driven document rather than a standard report.
example-prompt: Make a Word report, an Excel tracker, a PowerPoint deck and a PDF handout on the same subject, with a style derived from the topic (for example a lab notebook for a science course), no tables, and no default corporate palette.
---

# Atelier de documents atypiques

Un document doit ressembler à un objet, pas à un modèle. Le but est d'échapper à deux moules : le rapport bleu et gris de bureau (le « slop » des documents) et le modèle de cabinet de conseil (le « monoculture » des présentations). Ce skill applique la même discipline que `tactile-atelier-web`, mais sur papier, feuilles et diapositives.

## Thèse : le style est relatif au contexte

Il n'existe pas de look unique. Le style se déduit du sujet, de ce qui est dit, du public et des exigences de la demande (voir `references/contexte.md`). Le fil conducteur n'est pas une apparence : c'est que chaque choix a une raison tirée du contexte, et que rien n'est décoratif par défaut.

Les formes possibles sont nombreuses : planche d'atelier, carnet de laboratoire, affiche d'archive, dossier institutionnel sobre, fiche pédagogique ludique, rapport épuré. La « planche d'atelier » n'est qu'une option parmi d'autres, à choisir seulement si le sujet s'y prête. Le rejet du modèle bleu et gris de bureau reste la règle de départ, mais le contexte peut le contredire.

## Les quatre piliers

1. **Matérialité choisie selon le contexte** : fond, grain et finition se choisissent pour le sujet (papier chaud pour l'histoire, fond sombre pour la nuit, surface nette pour la science). Éviter par défaut le fond blanc pur et le bandeau bleu d'entreprise, sauf si la demande les impose.
2. **Organisation par grille lisible** : marges asymétriques, une colonne de marge pour les index et les notes, grille de 8 pt. Pas de tableau : les données se présentent en listes alignées sur des taquets de tabulation, en fiches ou en graphiques.
3. **Hiérarchie par échelle, pas par couleur** : un très grand chiffre ou un mot-titre sert de repère, le texte reste sobre. La couleur ne sert qu'à coder un sens, jamais à décorer.
4. **Trois voix typographiques** : un titre à caractère, un texte courant lisible, un registre chiffré. Les polices sont choisies selon le contexte (voir `references/contexte.md`), jamais par défaut. Un registre formel reste possible si le sujet ou la demande l'exige ; il doit alors être choisi, pas subi.

## Tout est relatif au contexte

Ce qui suit se décide pour chaque document, pas une fois pour toutes :

- **Forme** : carnet, affiche, dossier sobre, fiche ludique, rapport épuré.
- **Disposition** : densité, marges, repères, ordre de lecture (`references/grille.md`).
- **Polices** : titre, texte, registre chiffré (`references/contexte.md`, section 3).
- **Couleurs** : fond, encre, accents (section suivante).
- **Format et mise en page** : Word, Excel, PowerPoint, PDF, chacun selon le contenu.
- **Animations** : nulles, sobres ou marquées selon le ton (`references/powerpoint.md`).

Les valeurs données dans les fichiers de référence sont des points de départ. Les règles techniques (titres stylés, listes natives, contrôle PDF) restent fixes ; les choix esthétiques ne le sont pas.

## Couleurs : tirées du contexte, jamais par défaut

Il n'existe pas de palette fixe. Chaque document a sa palette, dérivée de trois sources, dans cet ordre de priorité :

1. **La demande explicite** de la personne (couleurs citées, charte imposée, interdictions).
2. **Ce qui est dit dans le sujet** : lieu, époque, matière, émotion, public (voir `references/contexte.md`).
3. **Le caractère du document** : ce qu'il imite (affiche, carnet, partition, fiche).

Règles de construction :

- Une palette = un fond, une encre, au plus deux accents. Les gris sont teintés par la couleur du fond.
- Toujours vérifier le contraste texte/fond (≥ 4,5:1) avant livraison.
- Les couleurs vives ne servent qu'à coder un sens ; elles ne décorent pas.
- Pas de bleu d'entreprise, de vert « succès » ou de rouge « alerte » par défaut : ils ne sont autorisés que si le contexte ou la demande les impose.

## Procédure

1. **Définir la forme du document** : quel type d'objet il doit être pour ce sujet et ce public (carnet, affiche, dossier sobre, fiche ludique…). Le noter en une phrase, avec la raison tirée du contexte.
2. **Lire le contexte** (`references/contexte.md`) : sujet, public, ton, exigences. En tirer la palette et les trois voix typographiques, et noter pourquoi.
3. **Construire la grille** : marges asymétriques, colonne de notes, rythme de 8 pt. Fichier de référence : `references/grille.md`.
4. **Produire le format voulu** selon le fichier de référence correspondant :
   - Word : `references/word.md`
   - Excel : `references/excel.md`
   - PowerPoint : `references/powerpoint.md`
   - PDF : `references/pdf.md`
5. **Contrôler le rendu** : convertir en PDF avec LibreOffice, rastériser, regarder chaque page ou chaque diapositive. Un document qui ressemble à un modèle par défaut est à refaire.

## Ce qu'il ne faut pas faire

- Pas de tableau par défaut, ni de bordures de tableau, sauf si le contenu ou la demande l'exige. Dans Excel, le quadrillage se masque si la feuille se lit comme un document (voir `references/excel.md`).
- Pas de « carte » aux coins arrondis et à ombre portée.
- Pas de puces à la chaîne : les listes sont numérotées ou marquées d'un signe propre au document (tiret cadratin, losange, chiffre romain).
- Pas de logo ni de bandeau d'entreprise inventé.
- Pas de texte de remplissage.
- Ne jamais citer un chiffre ou une source inventés.

## Vérifications avant livraison

- Le fichier s'ouvre et se convertit en PDF sans erreur.
- Aucun tableau ni bordure de tableau dans le rendu.
- La palette et les polices découlent du contexte noté à l'étape 2, et le contraste texte/fond est ≥ 4,5:1.
- Chaque page ou diapositive a un point de lecture clair.
- Aucune mention de l'outil qui a généré le document.
