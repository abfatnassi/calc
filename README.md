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
| `robots.txt` | Exclut le site des moteurs de recherche |

## Licence

MIT
