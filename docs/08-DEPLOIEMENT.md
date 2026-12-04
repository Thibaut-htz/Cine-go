# 08 — Déploiement

## Avant livraison

- Sauvegarder la base de données.
- Vérifier la version PHP et les extensions.
- Définir les variables secrètes hors du dépôt.
- Vérifier les droits de fichiers.
- Activer HTTPS.
- Configurer et vérifier le domaine dans HeiwaStream.
- Configurer le webhook et son secret dédié.
- Désactiver l'affichage détaillé des erreurs.

## Déploiement

1. Déployer le commit validé.
2. Installer les dépendances requises.
3. Appliquer les migrations après revue.
4. Vider les caches si nécessaire.
5. Tester accueil, recherche, fiche, disponibilité et lecteur.
6. Tester la réception du webhook.
7. Vérifier les logs.

## Retour arrière

Conserver le commit précédent et une sauvegarde SQL vérifiée avant les migrations. Prévoir une procédure de rollback documentée.
