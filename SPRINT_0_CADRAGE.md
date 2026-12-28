# Sprint 0 — Cadrage du carnet de rucher

**Version :** 0.1  
**État :** proposition de cadrage, à valider sur le terrain avant développement

## 1. Vision

Créer un carnet de rucher utilisable principalement sur iPhone, y compris lorsque l’apiculteur porte des gants. Une visite doit pouvoir être lancée à la voix, associée à une ruche identifiée par ses lettres et chiffres peints, documentée par vidéo et remarques dictées, puis retrouvée dans l’historique.

L’application est prévue pour des utilisateurs parlant français, arabe et/ou dialecte tunisien. Une même personne peut changer de langue ou mélanger ces langues pendant une remarque.

## 2. Utilisateurs et contexte

- Apiculteur seul ou petite équipe.
- Utilisation au rucher, téléphone fixé au torse ou porté sur soi.
- Mains souvent occupées et protégées par des gants.
- Éclairage, cadrage, réseau et bruit variables.
- Les données doivent rester associées à la bonne ruche même si la lecture de l’identifiant ou la transcription est incertaine.

## 3. Parcours cible d’une visite

1. L’utilisateur ouvre l’application et choisit « nouvelle visite », ou prononce sa commande configurée.
2. L’application annonce qu’elle écoute et cherche l’identifiant peint dans la caméra.
3. L’identifiant proposé est montré et, si possible, prononcé. L’utilisateur le confirme à la voix ou par un grand bouton. Une lecture incertaine ne doit pas être attribuée silencieusement à une ruche.
4. L’application enregistre l’heure de début et démarre la capture vidéo selon le réglage retenu.
5. Pendant l’inspection, l’utilisateur dicte librement ses remarques. L’application fournit un retour sonore bref au besoin, sans commentaire vocal intrusif.
6. L’utilisateur termine par une commande vocale personnalisée ou un bouton accessible avec des gants. La détection de remise du couvercle reste une piste ultérieure et doit demander confirmation.
7. L’application arrête la capture, enregistre l’heure de fin et prépare un résumé avec transcription, médias et éventuelles tâches proposées.
8. L’utilisateur peut corriger la transcription, confirmer l’association des médias et enregistrer la visite. Une visite interrompue doit pouvoir être reprise ou marquée incomplète.

## 4. Périmètre proposé du premier prototype

### Inclus

- Interface mobile d’abord, installable depuis Safari sur iPhone, avec accès web sur ordinateur.
- Création de ruchers et de ruches avec identifiant libre (lettres et chiffres).
- Historique et fiche de visite : date, heures, notes, état brouillon/terminée.
- Parcours de visite avec grands contrôles utilisables avec des gants.
- Commandes essentielles par voix et par boutons.
- Dictée/transcription en français, arabe et tunisien à évaluer ; texte conservé dans sa langue d’origine et modifiable.
- Capture vidéo et association à une visite, sous réserve des essais de compatibilité iPhone et des limites de stockage définies au Sprint 0.
- États de reconnaissance visibles : confirmé, incertain ou à corriger.

### Hors périmètre initial

- Diagnostic automatique fiable des œufs, du couvain, des réserves ou du varroa.
- Recommandations autonomes de traitement ou de récolte.
- Détection automatique de la fermeture du couvercle comme seule preuve de fin.
- Partage multi-utilisateur avancé et gestion de rôles complexes.

L’analyse d’images pourra être étudiée après constitution d’images réelles annotées et mesure de sa qualité. Les alertes ou suggestions futures devront expliquer leur motif et rester à confirmer par l’apiculteur.

## 5. Langues et voix

### Interface

- Français et arabe au minimum.
- Mise en page arabe de droite à gauche, y compris navigation, champs, boutons et listes.
- Choix de langue visible dans les réglages ; mémorisation par utilisateur.

### Dictée

- Français, arabe et dialecte tunisien à tester séparément.
- Autoriser le mélange tunisien/français/arabe dans une seule note.
- Garder le texte transcrit sans traduction automatique imposée.
- Permettre la correction avant validation et signaler une transcription incertaine.

### Commandes

- Commandes de démarrage et de fin configurables par l’utilisateur, notamment en tunisien.
- Commandes courtes distinctes des remarques libres afin d’éviter qu’une observation soit interprétée comme une commande.
- Boutons de secours disponibles à tout moment.
- Évaluer la reconnaissance avec plusieurs locuteurs, accents, bruit et téléphone porté au torse.

**Critère de validation linguistique :** le Sprint 2 ne sera pas déclaré prêt au terrain tant que des locuteurs représentatifs n’auront pas réussi les commandes de début et de fin et corrigé leurs transcriptions dans chaque langue annoncée comme prise en charge. Les résultats et limites par langue seront documentés ; aucune qualité de reconnaissance n’est présumée avant ces essais.

## 6. Médias, réseau et confidentialité — décisions du Sprint 0

Les décisions ci-dessous doivent être arrêtées avant l’architecture du Sprint 1 :

1. **Hors ligne :** quelles fonctions doivent être utilisables sans réseau ? Proposition : créer/terminer une visite, dicter ou saisir des notes, enregistrer localement les médias, synchroniser plus tard.
2. **Vidéo :** conserver la vidéo complète, des images extraites, ou les deux ? Choisir une durée maximale et une règle de suppression/export.
3. **Stockage :** capacité locale cible et avertissement avant saturation.
4. **Voix :** vérifier quelles fonctions de transcription sont disponibles sur iPhone selon la langue et si elles nécessitent Internet ; décider si un service distant est acceptable.
5. **Synchronisation :** compte utilisateur requis ou usage local initial ; comportement en cas de conflit entre appareils.
6. **Confidentialité :** emplacement des médias, sauvegarde, suppression et consentement clair avant tout envoi à un service externe.
7. **Identifiants peints :** alphabet/chiffres utilisés, taille, contraste et possibilité de doublons.
8. **Alertes vocales :** langue, volume, mode silencieux et conditions où elles ne doivent pas interrompre l’inspection.

## 7. Écrans à maquetter

1. **Accueil / ruchers** — liste des ruchers, recherche, bouton proéminent « Nouvelle visite ».
2. **Identification** — aperçu caméra, identifiant reconnu, niveau de confiance lisible, confirmation/correction.
3. **Visite en cours** — ruche, durée, état de capture, indicateur micro, gros boutons pause/terminer et retour discret.
4. **Résumé** — transcription éditable, médias, heures, tâches éventuelles, confirmation d’enregistrement.
5. **Fiche ruche** — identifiant, notes générales et historique chronologique.
6. **Réglages** — langue interface, langue/commandes vocales, stockage et synchronisation.

Les maquettes doivent couvrir l’orientation droite-à-gauche, les gants, la luminosité extérieure et l’usage sans interaction fine.

## 8. Critères de sortie du Sprint 0

- Parcours de visite validé par l’apiculteur, y compris interruption et erreur d’identification.
- Liste des données d’une ruche et d’une visite figée pour le prototype.
- Choix documentés concernant hors-ligne, vidéo, stockage, voix et synchronisation.
- Maquettes des six écrans examinées sur un format iPhone.
- Commandes de départ/fin rédigées en français et en tunisien, avec variantes à compléter par les locuteurs ; flux arabe défini.
- Plan d’essais terrain et critères de réussite pour chaque langue.
- Risques techniques principaux vérifiés sur l’iPhone cible avant engagement sur une fonction.

## 9. Questions ouvertes à trancher

- Quel modèle d’iPhone et quelle version d’iOS seront utilisés pour les essais ?
- Le rucher a-t-il généralement une connexion mobile ?
- Préférez-vous conserver toutes les vidéos ou surtout des images extraites ?
- Les ruches auront-elles des identifiants uniques à l’échelle de tous les ruchers ?
- Quelles phrases tunisiennes naturelles souhaitez-vous utiliser pour commencer et terminer une visite ?
- L’application sera-t-elle d’abord utilisée par une seule personne ou par plusieurs apiculteurs ?

## 10. Proposition de découpage après cadrage

- **Sprint 1 — Registre de base :** ruchers, ruches, visites saisies manuellement, historique et interface mobile.
- **Sprint 2 — Voix :** commandes, transcription multilingue, correction et essais linguistiques.
- **Sprint 3 — Caméra :** lecture assistée de l’identifiant, vidéo, attachement et contrôle du stockage.
- **Sprint 4 — Fiabilité terrain :** hors-ligne, reprise après interruption, synchronisation et essais prolongés.
- **Sprint 5 — Rappels :** tâches, alertes et suggestions explicables.
- **Sprint 6 — Étude vision :** collecte autorisée, annotation et évaluation hors ligne des classes d’images.
