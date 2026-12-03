# Calculatrice

Calculatrice web légère, installable sur iPhone et Android (PWA).
Fonctionne hors ligne, sans publicité, sans suivi, sans connexion réseau.

## Installation sur iPhone

1. Ouvrir le site dans **Safari**.
2. Toucher **Partager** puis **Sur l'écran d'accueil**.

## Publication avec GitHub Pages

**Settings > Pages > Build and deployment** : Source `Deploy from a branch`,
Branch `main`, dossier `/ (root)`, puis **Save**.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | Application complète (HTML, CSS, JS) |
| `manifest.json` | Nom, icônes et mode plein écran |
| `sw.js` | Cache hors ligne |
| `icon-180.png`, `icon-512.png` | Icônes |
| `liens.json` | Tuiles ajoutées au coffre (liens publics uniquement) |
| `robots.txt` | Exclut le site des moteurs de recherche |

## Licence

MIT

## Ajouter une tuile

Modifier `liens.json` sur GitHub et ajouter une ligne :

```json
{"n": "Nom", "u": "https://site.com/", "c": "#1A73C9"}
```

La tuile apparaît à la prochaine ouverture du coffre. Ce dépôt est public :
n'y mettez jamais d'informations privées.
