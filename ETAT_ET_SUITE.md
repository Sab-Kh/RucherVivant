# État du prototype

## Validation utilisateur

Le prototype fonctionnel de base a été consulté et validé comme point de départ. Le travail peut continuer par étapes, en gardant l’interface simple et en améliorant le parcours mobile.

## État actuel

Le Sprint 1 fournit une page HTML autonome avec ruchers, ruches, visites, notes et historique. Les données de cette version résident dans le navigateur et ne sont pas encore synchronisées.

## Suite proposée

1. Améliorer le parcours tactile pour iPhone et rendre l’état de sauvegarde plus explicite.
2. Ajouter l’interface française/arabe avec mise en page RTL.
3. Préparer l’installation PWA et un vrai fonctionnement hors ligne servi depuis le Web.
4. Faire un essai réel sur iPhone 16 avant d’engager caméra et transcription.
5. Intégrer ensuite capture média, dictée et commandes vocales dans des étapes séparées.

## Limites à garder en vue

- Ouvrir directement le fichier HTML permet seulement une démonstration locale ; caméra, installation et service worker nécessitent un site servi en HTTPS.
- Le stockage local du navigateur n’est pas une sauvegarde durable ni une synchronisation multi-appareil.
- La reconnaissance des caractères peints et la transcription du tunisien/arabe doivent être évaluées avec de vrais échantillons.
