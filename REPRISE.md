# Point de reprise — Carnet de rucher

Mis à jour le 28 décembre 2026. Projet : `C:\Users\HP\PyCharmMiscProject\apiculture_app`.

## État

Prototype web local en français avec bascule arabe RTL partielle. CRUD ruchers/ruches/visites, actions à suivre avec alertes d’échéance à l’ouverture et notifications système facultatives, export/import JSON, stockage média IndexedDB prévu, cache PWA. Les observations sont multiples par visite, éditables et supprimables une par une ; les anciens champs de notes migrent à l’ouverture. Les scripts sont inclus avant la fermeture de body.

## Fichiers

- `index.html` — document et interface
- `crud.js` — CRUD et sauvegardes
- `tasks.js` — actions à suivre
- `media.js` — IndexedDB photos/vidéos
- `comments.js` — observations multiples
- `reminders.js` — alertes locales d’échéance
- `sw.js`, `manifest.webmanifest`, `icon.svg` — PWA

## Suite

- Compléter RTL et traduire les formulaires, messages et états dynamiques.
- Ajouter un import/export des médias ou garder l’omission explicitement documentée.
- Hébergement HTTPS, comptes et synchronisation multi-appareil (choix technique requis).
- Essais caméra/micro iPhone 16 reportés selon la demande.
- OCR des identifiants et analyse de cadres nécessitent un jeu d’images annoté ; pas implémentés.

Ne pas recommencer le cadrage. Examiner les fichiers avant reprise.
