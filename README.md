# atelier-documents-atypiques

**Des documents dont le style vient du sujet, pas d'un modèle.** Un skill pour produire des fichiers Word, Excel, PowerPoint et PDF dont les couleurs, polices et formes se déduisent du contexte, de la demande et du public.

## Ce que fait le skill

- Choisit la forme du document selon le contexte (carnet, affiche, dossier sobre, fiche ludique…), avec la raison notée.
- Dérive la palette et les polices du sujet, en priorité sur la demande explicite.
- Impose une grille à 8 pt et une colonne de notes en marge.
- Évite par défaut les tableaux, les bordures et le bleu d'entreprise, sauf si la demande les impose.
- Donne un guide par format et un contrôle de rendu en PDF.

## Installation

### Claude Code (plugin, une commande)
```
/plugin marketplace add grayhawk225-pixel/atelier-documents-atypiques-skill
/plugin install atelier-documents-atypiques@atelier-documents-atypiques
```

### CLI universelle (`skills.sh`)
```bash
npx skills add grayhawk225-pixel/atelier-documents-atypiques-skill
```

### Copie manuelle
Copier le dossier `skills/atelier-documents-atypiques` dans le répertoire de skills de votre agent (`~/.claude/skills/`, `.cursor/skills/`, `~/.agents/skills/`, `.github/skills/`).

## Structure du dépôt

```
.
├── .claude-plugin/
│   └── marketplace.json      # installation en une commande
└── skills/atelier-documents-atypiques/
├── SKILL.md
└── references/
    ├── contexte.md
    ├── grille.md
    ├── word.md
    ├── excel.md
    ├── powerpoint.md
    └── pdf.md
```

## Licence

MIT. Voir [LICENSE](LICENSE).
