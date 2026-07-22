# Architecture — Programme de la Semaine

## Vue d'ensemble

Application web standalone mono-fichier destinée aux streamers. L'utilisateur compose un planning hebdomadaire via une interface de formulaire, visualise le résultat en temps réel sur un fond personnalisé, puis exporte le tout en image PNG 1365x768px. L'asset `Background.png` fourni fait 1920x1080px et est mis à l'échelle vers cette sortie logique. Aucun framework, aucune dépendance externe, aucun serveur requis.

## Diagramme des couches

```
┌─────────────────────────────────────────────────────────┐
│                    programme_semaine_index.html          │
│                                                         │
│  ┌───────────────────────────────────────────────────┐  │
│  │  <style>  — CSS embarqué                          │  │
│  │  • Layout fixe 1365x768 (.stage)                  │  │
│  │  • Colonnes absolues (7 jours)                    │  │
│  │  • Panneau de contrôle (#controls)                │  │
│  └───────────────────────────────────────────────────┘  │
│                                                         │
│  ┌───────────────────────────────────────────────────┐  │
│  │  <body>  — Structure HTML                         │  │
│  │  • #stage : zone planning (background-image)      │  │
│  │  • #controls : formulaire d'ajout de créneaux     │  │
│  │  • <datalist id="games"> : autocomplétion jeux    │  │
│  └───────────────────────────────────────────────────┘  │
│                                                         │
│  ┌───────────────────────────────────────────────────┐  │
│  │  <script>  — JavaScript embarqué                  │  │
│  │                                                   │  │
│  │  ┌─────────────┐  ┌──────────────┐               │  │
│  │  │ Données     │  │ UI / DOM     │               │  │
│  │  │ games[]     │→ │ colonnes     │               │  │
│  │  │ (catalogue) │  │ checkboxes   │               │  │
│  │  └─────────────┘  │ datalist     │               │  │
│  │                    └──────┬───────┘               │  │
│  │                           │                       │  │
│  │                    ┌──────▼───────┐               │  │
│  │                    │ Interactions │               │  │
│  │                    │ addBtn       │               │  │
│  │                    │ clearBtn     │               │  │
│  │                    │ exportBtn    │               │  │
│  │                    └──────┬───────┘               │  │
│  │                           │                       │  │
│  │                    ┌──────▼───────┐               │  │
│  │                    │ Export       │               │  │
│  │                    │ Canvas 2D   │               │  │
│  │                    │ → PNG       │               │  │
│  │                    └──────────────┘               │  │
│  └───────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘

Fichiers externes :
  Background.png ← image source (1920x1080), affichée en 1365x768
  Colonne prog.psd ← source Photoshop (design)
```

## Structure du projet

| Fichier | Rôle |
|---|---|
| `programme_semaine_index.html` | Application complète : HTML + CSS + JS en un seul fichier |
| `Background.png` | Image source du planning (1920x1080px), mise à l'échelle en 1365x768 par CSS et Canvas |
| `Colonne prog.psd` | Fichier source Photoshop pour le design des colonnes |
| `README.md` | Documentation utilisateur et instructions d'installation |

## Catalogue de jeux

Le tableau `games` (ligne ~112 du HTML) contient les jeux disponibles. Chaque entrée :

```javascript
{ name: 'Nom du jeu', color: '#HEXCODE', path: 'logo.png' }
```

- `color` sert de placeholder visuel (bloc coloré) en attendant de vrais logos
- `path` est prévu pour de futures images mais n'est pas utilisé actuellement
- 16 jeux pré-configurés (CS2, Valorant, Minecraft, etc.)

## Patterns imposés

### Positionnement des colonnes

Les 7 colonnes (lundi → dimanche) sont positionnées en absolu dans `#stage` :
- Largeur : `Math.floor(1365 / 7)` = 195px par colonne
- Top : 52px (sous le header du background)
- Bottom : 18px (au-dessus du footer du background)
- Ces valeurs sont calées sur le `Background.png` — les modifier casse l'alignement

### Un seul créneau par jour

Le comportement actuel remplace le créneau existant dans une colonne quand on en ajoute un nouveau. Les deux éléments visuels `.game-pill` et `.time-badge` sont supprimés ensemble avant d'insérer le nouveau créneau, afin d'éviter l'accumulation de badges horaires.

### Export Canvas

L'export dessine sur un `<canvas>` invisible :
1. Charger `Background.png` comme image de fond
2. Pour chaque colonne avec données, dessiner le rectangle coloré jusqu'au bord supérieur du badge horaire, sans chevauchement, puis le texte du jeu et le badge
3. Générer le PNG via `canvas.toDataURL('image/png')` et déclencher le téléchargement

La fonction `roundRect()` est un utilitaire pour dessiner des rectangles à coins arrondis sur le canvas.

### Données stockées sur le DOM

Les métadonnées de chaque colonne (jeu, couleur, horaire) sont stockées via `dataset.*` sur l'élément DOM de la colonne. Il n'y a pas de modèle de données séparé — le DOM est la source de vérité.

## Anti-patterns à éviter

- **Ne pas ajouter de framework** (React, Vue, etc.) — le projet est volontairement standalone et léger
- **Ne pas modifier la sortie logique 1365x768** sans mettre à jour toutes les constantes associées (CSS + JS) et vérifier la mise à l'échelle de l'asset source 1920x1080
- **Ne pas séparer le CSS/JS dans des fichiers externes** sans raison forte — le caractère mono-fichier est un choix de distribution (un seul fichier à partager)
- **Ne pas utiliser `innerHTML` avec du contenu utilisateur non sanitisé** — le projet utilise `textContent` et `createElement`, préserver ce pattern
- **Ne pas introduire de dépendance CDN** — le projet doit fonctionner hors-ligne

## Dépendances externes

| Dépendance | Type | Rôle |
|---|---|---|
| `Background.png` | Asset local | Image source 1920x1080px, redimensionnée vers la sortie 1365x768px |
| Navigateur moderne | Runtime | Support Canvas 2D, `datalist`, ES2015+ |

Aucune dépendance npm, CDN, ou serveur.

## Stratégie de test

Aucun framework de test en place. La vérification est manuelle :
1. Ouvrir le fichier HTML dans un navigateur
2. Ajouter des créneaux sur plusieurs jours
3. Vérifier l'alignement visuel avec le fond
4. Exporter en PNG et vérifier la fidélité du rendu
