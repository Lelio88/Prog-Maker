# Prog-Maker — Contexte d'Opération et Garde-Fous Agentiques

Résolvez les problèmes sans introduire de régression ni de dette technique architecturale.

## I. Finalité

**Application** : Programme de la Semaine — générateur de planning hebdomadaire visuel pour streamers.
**Objectif métier** : permettre de planifier des sessions de jeux par jour avec horaires, puis exporter le résultat en image PNG (1365x768) pour partage sur les réseaux sociaux.

## II. Architecture

**Modèle** : application standalone single-file (HTML + CSS + JS embarqués, zéro dépendance).

**Détails complets** (structure, flux, anti-patterns) : voir [`docs/architecture.md`](./docs/architecture.md).

Topologie rapide :
- `programme_semaine_index.html` — application complète (UI, logique, export canvas)
- `Background.png` — image source 1920x1080, mise à l'échelle dans le planning
- `Colonne prog.psd` — source Photoshop de la maquette

## III. Pile Technologique

*Aucun gestionnaire de dépendances. Tout est embarqué dans le fichier HTML.*

- **Langage** : JavaScript vanilla (ES2015+)
- **Rendu** : HTML5 + CSS3 (positionnement absolu, gradients)
- **Export** : API Canvas 2D (`toDataURL('image/png')`)

## IV. Garde-Fous non négociables

1. **Zéro dépendance externe** — pas de CDN, pas de npm, tout reste inline ou local
2. **Dimensions fixes** — la zone et l'export font 1365x768px ; le `Background.png` source fait 1920x1080px et est mis à l'échelle
3. **Export pixel-perfect** — le rendu Canvas doit reproduire fidèlement le DOM (positions, couleurs, polices)
4. **Standalone** — le fichier HTML doit fonctionner en ouvrant directement dans un navigateur (pas de serveur requis)

## V. Flux de Travail (Explore → Plan → Code → Verify)

1. **Exploration** — lire `programme_semaine_index.html` pour comprendre la structure existante
2. **Planification** — soumettre l'approche pour tout changement non trivial
3. **Implémentation** — modifier le fichier HTML unique, tester visuellement dans le navigateur
4. **Vérification** — ouvrir le fichier dans un navigateur, vérifier l'affichage et l'export PNG

## VI. Commandes de Développement

```bash
# Lancer l'application (aucun build nécessaire)
# Ouvrir programme_semaine_index.html dans un navigateur

# Serveur local si besoin (pour éviter les restrictions CORS sur les images)
python -m http.server 8000
# puis ouvrir http://localhost:8000/programme_semaine_index.html
```

## VII. Maintenance documentaire

**Règle d'or** : le diff du code et le diff de la doc doivent être dans **le même commit**.

| Modification | Fichier à mettre à jour |
|---|---|
| Ajout/suppression de jeu dans le catalogue | Section « Catalogue de jeux » de `docs/architecture.md` |
| Changement de dimensions du planning | `CLAUDE.md` (garde-fou #2) + `docs/architecture.md` |
| Nouvel anti-pattern découvert | Section « Anti-patterns » de `docs/architecture.md` |

## VIII. Contexte de Session

- **Dernier focus** : —
- **Focus immédiat** : —
