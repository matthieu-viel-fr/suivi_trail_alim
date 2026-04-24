# Trail Nutrition Planner

Page web statique affichant un **planning de nutrition personnalisé** pour un trail, avec les heures exactes de prise alimentaire calculées dynamiquement depuis une heure de départ configurable.

Conçue pour être consultée sur téléphone pendant la course — grande lisibilité, pas de connexion requise.

## La course

| | |
|---|---|
| **Distance** | 47 km |
| **Lieu** | La Réunion |
| **Départ** | Terre-Sainte, Saint-Pierre — 07h00 |
| **Arrivée** | Chalet des Pâtres — estimée 14h00–15h00 (7h à 8h de course) |

## Fonctionnalités

- Planning horaire complet (H+0 à H+8), découpé en 7 tranches avec phase et couleur distinctives
- Heures exactes calculées dynamiquement en JS — modifier l'heure de départ suffit à tout recaler
- Alertes sodium ⚠ et notes ℹ intégrées dans le planning
- Tableau récapitulatif : glucides et sodium par aliment, totaux et moyennes horaires
- Recette de boisson isotonique maison par flasque

## Technique

Un seul fichier `index.html` — CSS et JS inline, aucune dépendance externe, aucun build tool.

**Modifier l'heure de départ** : éditer les deux constantes en haut du `<script>` dans `index.html` :

```js
const DEPART_HEURE  = 7;
const DEPART_MINUTE = 0;
```

Toutes les heures affichées se recalculent automatiquement.

**Modifier les aliments** : éditer le tableau `SECTIONS` dans le même bloc `<script>`. Chaque item a un `type` (`timed`, `range`, `continu`, `warning`, `info`) et un `offset` en minutes depuis le départ.

## Déploiement

Le workflow `.github/workflows/deploy.yml` publie automatiquement `index.html` sur **GitHub Pages** à chaque push sur `main`.

Pour activer GitHub Pages : *Settings → Pages → Source → GitHub Actions*.

Une alternative SSH (déploiement sur serveur perso via `appleboy/ssh-action`) est documentée en commentaire dans le workflow, avec les secrets à configurer : `SSH_HOST`, `SSH_USER`, `SSH_KEY`, `DEPLOY_PATH`.

## Utilisation locale

Ouvrir `index.html` directement dans un navigateur — aucun serveur nécessaire.
