# Maquettes fonctionnelles — Carnet de rucher

**Version :** 0.1 — maquettes textuelles pour revue sur iPhone  
**Décisions intégrées :** hors ligne requis ; courte vidéo et images extraites ; usage individuel au départ avec ouverture future à d’autres ; identifiant unique par ruche ; commandes vocales en arabe à définir ultérieurement.

## Principes d’interface

- Priorité au téléphone et à l’usage avec des gants : commandes larges, espacées, actions principales dans la zone facile à atteindre.
- Contraste élevé et texte lisible à l’extérieur.
- La visite et les médias sont enregistrés localement sans réseau ; l’état de synchronisation est visible.
- Une identification incertaine ou une transcription incertaine demande confirmation.
- Pendant l’inspection, éviter les dialogues et messages qui exigent de toucher l’écran.
- L’interface arabe doit être mise en page de droite à gauche ; ne pas mélanger l’ordre des chiffres et identifiants.

## Écran 1 — Accueil / ruchers

```text
┌─────────────────────────────┐
│ Carnet de rucher       ⚙    │
│ ● Hors ligne — sauvegarde   │
│   locale active             │
│                             │
│ [ + NOUVELLE VISITE       ] │
│                             │
│ Mes ruchers                 │
│ ┌─────────────────────────┐ │
│ │ Rucher Nord             │ │
│ │ 12 ruches · 3 à revoir  │ │
│ │ Dernière visite : ...   │ │
│ └─────────────────────────┘ │
│ ┌─────────────────────────┐ │
│ │ Rucher Jardin           │ │
│ │ 6 ruches                │ │
│ └─────────────────────────┘ │
│                             │
│ Visites récentes            │
│ Ruche TN-001 · aujourd’hui  │
└─────────────────────────────┘
```

**Actions :** démarrer une visite, ouvrir un rucher, rechercher une ruche, consulter une visite récente.

**États à prévoir :** aucune ruche créée (proposer d’ajouter une ruche) ; synchronisation en attente ; stockage presque plein.

## Écran 2 — Identification de la ruche

```text
┌─────────────────────────────┐
│ ← Nouvelle visite           │
│ Étape 1 sur 3 · Ruche       │
│                             │
│ ┌─────────────────────────┐ │
│ │                         │ │
│ │    APERÇU CAMÉRA        │ │
│ │                         │ │
│ └─────────────────────────┘ │
│                             │
│ Identifiant lu              │
│          TN-001             │
│ Lecture à confirmer         │
│                             │
│ [ OUI, C’EST CETTE RUCHE  ] │
│ [ Choisir / saisir un ID  ] │
│                             │
│ Pas de réseau : visite      │
│ enregistrée sur l’iPhone.   │
└─────────────────────────────┘
```

**Comportement :** montrer la lecture candidate ; ne jamais rattacher une visite à un ID incertain sans confirmation. L’ID manuel peut être recherché ou saisi. Un ID inconnu déclenche une proposition d’ajout, sans créer de doublon silencieux.

**Point technique à valider :** reconnaissance des caractères peints avec la caméra de l’iPhone, lumière et distance réelles. Prévoir confirmation manuelle dans tous les cas.

## Écran 3 — Visite en cours

```text
┌─────────────────────────────┐
│ VISITE EN COURS             │
│ Ruche TN-001 · Rucher Nord  │
│ Début 10:42 · durée 06:18   │
│                             │
│ ● VIDÉO ENREGISTRÉE         │
│ 00:24 / limite configurée   │
│ 3 images nettes conservées  │
│                             │
│ Micro : écoute de notes     │
│ Langue : réglage choisi     │
│ Dernière note :             │
│ « … » (aperçu si disponible)│
│                             │
│ [ + AJOUTER UNE NOTE      ] │
│                             │
│ [ PAUSE ]  [ TERMINER      ]│
│                             │
│ Enregistré sur cet iPhone   │
└─────────────────────────────┘
```

**Comportement :** commande de début et de fin vocale quand les phrases seront définies ; gros boutons de secours toujours disponibles. Indicateurs visibles de capture vidéo et de microphone. En cas d’interruption, conserver un brouillon récupérable. La fin détectée par couvercle n’est pas incluse dans le prototype initial.

**Vidéo :** courte séquence avec durée maximale à décider au cadrage technique. Extraire des images nettes selon une règle à évaluer. L’utilisateur peut garder la vidéo et les images ; aucun envoi distant sans information claire.

## Écran 4 — Résumé et validation

```text
┌─────────────────────────────┐
│ Vérifier la visite          │
│ Ruche TN-001                │
│ Aujourd’hui · 10:42–10:49   │
│                             │
│ Notes transcrites           │
│ ┌─────────────────────────┐ │
│ │ Texte modifiable dans   │ │
│ │ la langue d’origine     │ │
│ └─────────────────────────┘ │
│ [ Réécouter ] [ Corriger ]  │
│                             │
│ Médias                     │
│ [image] [image] [vidéo]    │
│ 3 images · vidéo courte    │
│                             │
│ Tâches à ajouter (option)   │
│ [ + Ajouter une tâche     ] │
│                             │
│ [ ENREGISTRER LA VISITE   ] │
│ Brouillon local · hors ligne│
└─────────────────────────────┘
```

**Comportement :** la transcription reste modifiable ; la visite peut être enregistrée sans réseau. À la reconnexion, afficher qu’elle est synchronisée ou en attente. Les tâches sont saisies par l’utilisateur dans cette première version ; pas de recommandation automatique.

## Écran 5 — Fiche ruche et historique

```text
┌─────────────────────────────┐
│ ← Rucher Nord               │
│ Ruche TN-001                │
│ Identifiant unique          │
│                             │
│ [ DÉMARRER UNE VISITE     ] │
│                             │
│ Historique                  │
│ Aujourd’hui · visite        │
│ 18 déc. · visite            │
│ 02 déc. · visite            │
│                             │
│ Ouvrir une visite pour      │
│ notes, images et vidéo.     │
└─────────────────────────────┘
```

**Comportement :** liste chronologique ; accès aux notes et médias ; filtre/recherche par ID.

## Écran 6 — Réglages

- Langue de l’interface : français / arabe.
- Langue de dictée : à choisir ; options français, arabe, dialecte tunisien selon les capacités validées.
- Commandes vocales : à définir en arabe ultérieurement ; activer/désactiver la commande vocale.
- Vidéo : durée courte maximale, qualité et conservation (valeurs à fixer après essais de stockage).
- Stockage : espace utilisé, médias en attente de synchronisation.
- Compte/synchronisation : usage individuel initial ; structure compatible avec plusieurs apiculteurs plus tard.

## Flux et cas d’erreur à maquetter

1. **Réseau absent :** bannière « enregistré sur cet iPhone », jamais de blocage de visite.
2. **ID illisible :** saisie/recherche manuelle ; aucun rattachement approximatif silencieux.
3. **ID inconnu ou doublon potentiel :** demander validation avant création.
4. **Micro indisponible / reconnaissance échouée :** continuer la visite ; note manuelle possible ; boutons de début/fin accessibles.
5. **Vidéo interrompue ou stockage insuffisant :** signal explicite ; conserver notes et métadonnées ; proposer de poursuivre sans vidéo.
6. **Application fermée ou iPhone redémarré :** retrouver un brouillon local et proposer reprise ou clôture incomplète.
7. **Synchronisation conflictuelle :** préserver les deux versions jusqu’à décision ; le multi-utilisateur arrivera plus tard.
8. **Arabe RTL :** vérifier saisie mixte arabe/français et identifiants latins/chiffres.

## Décisions restantes avant Sprint 1

- iPhone et version iOS de référence pour les essais.
- Durée maximale de la courte vidéo, qualité et règle d’extraction des images.
- Définition de la confirmation d’identifiant, notamment lecture seule ou confirmation vocale aussi.
- Modèle de données de base et politique de sauvegarde/synchronisation.
- Phrases de commandes vocales en arabe (à définir plus tard, selon la décision utilisateur).

## Critères de revue des maquettes

- L’action principale est identifiable rapidement et utilisable avec des gants.
- L’état hors ligne et la sauvegarde locale sont compréhensibles.
- Aucun écran ne cache une identification incertaine.
- L’enregistrement vocal et vidéo est indiqué sans ambiguïté.
- Le résumé permet de corriger le texte avant clôture.
- Les écrans sont lisibles en français et en arabe RTL, avec identifiants mixtes.
