# Programme de la Semaine — Planning Visuel pour Streamers

Crée ton planning de stream de la semaine en quelques clics, puis exporte-le en image pour le partager sur tes réseaux.

![Dimensions](https://img.shields.io/badge/format-1365×768-blue)

## Fonctionnalités

- Planifie tes sessions sur 7 jours avec horaires de début et de fin
- Choisis parmi 16 jeux pré-configurés (CS2, Valorant, Minecraft, Fortnite…)
- Recherche rapide par autocomplétion
- Sélection de plusieurs jours en une fois
- Aperçu en temps réel sur ton fond personnalisé
- Export en image PNG prête à poster

## Utilisation

1. Ouvre `programme_semaine_index.html` dans ton navigateur
2. Coche un ou plusieurs jours
3. Choisis les horaires et le jeu
4. Clique sur **Ajouter**
5. Répète pour chaque créneau
6. Clique sur **Télécharger l'image finale** pour récupérer ton planning en PNG

## Personnalisation

### Changer le fond

Remplace le fichier `Background.png` par ta propre image (1365×768 pixels).

### Ajouter un jeu

Ouvre `programme_semaine_index.html` dans un éditeur de texte et ajoute une ligne dans le tableau `games` :

```javascript
{name: 'Mon Jeu', color: '#FF00AA', path: 'monjeu.png'}
```

La couleur sert d'aperçu visuel dans le planning.

## Licence

Libre d'utilisation.
