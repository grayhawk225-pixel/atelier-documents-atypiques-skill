# PDF

Le PDF est produit à partir du document source (Word, PowerPoint) pour garder la même mise en page.

- **Conversion** : `soffice --headless --convert-to pdf fichier.docx` (ou `.pptx`, `.xlsx`).
- **Polices** : vérifier qu'elles sont embarquées (`pdffonts fichier.pdf`). Si une police manque, la remplacer par une police installée et le noter.
- **Métadonnées** : titre et auteur renseignés, aucun nom de logiciel générateur.
- **Lecture** : PDF en une seule colonne, marges asymétriques conservées, numéros de planche dans la marge.
- **Pas de tableau** : même règle que dans les documents sources.
- **Vérification** : `pdftoppm -jpeg -r 100` puis regarder chaque page. Vérifier qu'aucune page n'est vide ni coupée, et que les liens internes fonctionnent.
