# LUMEN — Personal Wellness Tracker

PWA statique en HTML/CSS/JavaScript, conçue pour GitHub Pages.

## Mise en ligne sur GitHub Pages
1. Sur GitHub, crée un dépôt public nommé `lumen-tracker`.
2. Dans le dépôt, clique sur **Add file → Upload files** et dépose les quatre fichiers (`index.html`, `manifest.json`, `sw.js`, `icon.svg`).
3. Clique sur **Commit changes**.
4. Ouvre **Settings → Pages**.
5. Dans **Build and deployment**, choisis **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
6. Attends la publication et ouvre `https://TON-PSEUDO.github.io/lumen-tracker/`.

## Installation
- iPhone : ouvre le site dans Safari → bouton Partager → **Sur l’écran d’accueil**.
- Android : ouvre le site dans Chrome → menu ⋮ → **Installer l’application** ou **Ajouter à l’écran d’accueil**.
- Ordinateur : utilise l’icône d’installation dans la barre d’adresse si elle apparaît.

## Fonctionnalités et limites
- Hydratation : ajouts rapides, correction, objectif réglable et journal.
- Routines : création/suppression, coche quotidienne et horaire de rappel.
- Sommeil : heures de coucher/lever, calcul de durée et indicateur indicatif fondé sur la durée.
- Données conservées dans `localStorage` sur le navigateur et l’appareil utilisés ; export JSON disponible.
- Service worker pour mettre en cache la coque de l'application après une première visite en ligne.
- Les notifications Web ne constituent pas une alarme garantie : le navigateur vérifie les rappels lorsque la page/l’application est ouverte et active. Une notification fiable lorsque l'app est totalement fermée nécessiterait un service push et un serveur.
- Le CDN Tailwind est inclus comme demandé ; le style principal est également écrit en CSS dans `index.html`. Le chargement initial de Tailwind nécessite une connexion internet.
- Pour servir une PWA, utilise HTTPS (GitHub Pages le fournit automatiquement). L'ouverture directe du fichier `index.html` (`file://`) ne permet pas l'installation PWA ni le service worker.
