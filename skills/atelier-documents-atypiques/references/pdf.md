# PDF

Le PDF est produit à partir du document source (Word, PowerPoint) pour garder la même mise en page.

- **Conversion** : `soffice --headless --convert-to pdf fichier.docx` (ou `.pptx`, `.xlsx`).
- **Polices** : vérifier qu'elles sont embarquées (`pdffonts fichier.pdf`). Si une police manque, la remplacer par une police installée et le noter.
- **Métadonnées** : titre et auteur renseignés, aucun nom de logiciel générateur.
- **Lecture** : la mise en page du document source est conservée ; elle doit rester lisible sur écran comme à l'impression.
- **Tableaux** : même règle que dans les documents sources, évités par défaut et permis si le contenu le demande.
- **Vérification** : `pdftoppm -jpeg -r 100` puis regarder chaque page. Vérifier qu'aucune page n'est vide ni coupée, et que les liens internes fonctionnent.
