# 09 — Feuille de route

## Phase 1 — Audit technique
- [ ] Inspecter tous les fichiers réels du MVC.
- [ ] Confirmer version PHP, extensions et dépendances.
- [ ] Inventorier les tables existantes.
- [ ] Vérifier les fichiers de configuration et retirer les secrets du code.

## Phase 2 — Contrat fournisseur
- [ ] Documenter les endpoints exacts HeiwaStream.
- [ ] Confirmer les paramètres et les réponses.
- [ ] Confirmer l'intégration du lecteur.
- [ ] Confirmer les opérations d'avis.
- [ ] Confirmer les événements, retries et signatures de webhook.

## Phase 3 — Services
- [ ] Ajouter la configuration serveur.
- [ ] Développer le client HTTP PHP.
- [ ] Ajouter la gestion des erreurs.
- [ ] Ajouter un cache par opération.
- [ ] Tester le client indépendamment des vues.

## Phase 4 — Site
- [ ] Accueil et nouveautés.
- [ ] Recherche.
- [ ] Fiches.
- [ ] Disponibilité.
- [ ] Lecteur.
- [ ] Avis et signalements.

## Phase 5 — Production
- [ ] Webhooks authentifiés et idempotents.
- [ ] Tests de sécurité.
- [ ] Monitoring sans secrets.
- [ ] Déploiement et rollback testés.

## Définition de terminé

Une fonctionnalité est terminée uniquement lorsqu'elle est implémentée, testée sur un environnement représentatif, documentée et validée avec des réponses réelles du fournisseur.
