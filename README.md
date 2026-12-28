# Carnet de rucher

## Fonctions locales du prototype

- CRUD des ruchers, ruches, visites et commentaires.
- Plusieurs observations indépendantes par visite, chacune modifiable ou supprimable ; les anciennes notes simples sont migrées vers une première observation.
- Actions à suivre par ruche, avec échéance et état terminé/réouvert. Les actions dues ou en retard sont signalées à l’ouverture ; les notifications système restent facultatives.
- Export/import JSON du registre et suppression locale avec confirmation.
- Français/arabe avec direction RTL de base.
- Médias caméra prévus avec IndexedDB, sans essai iPhone à ce stade.
- Coque PWA et scripts précachés pour réouverture hors ligne après premier chargement HTTPS.

## Limites

Données propres au navigateur/appareil ; aucune authentification ou synchronisation multi-appareil. L’export JSON ne contient pas les photos/vidéos IndexedDB. Reconnaissance des caractères peints, analyse des cadres et recommandations apicoles non implémentées. La dictée en arabe tunisien n’est pas garantie. Essais caméra/micro iPhone 16 reportés.

Ouvrir `index.html` pour les fonctions de registre. Service worker, installation iPhone, caméra et micro nécessitent HTTPS.
