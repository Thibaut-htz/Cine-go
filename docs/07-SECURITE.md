# 07 — Sécurité et secrets

## Règle absolue

Aucun secret réel ne doit être commité, même dans un dépôt privé. Un dépôt privé limite l'accès, mais ne remplace pas un gestionnaire de secrets.

## Secrets concernés

- Clé API HeiwaStream `hs_...`.
- Secret d'authentification du webhook.
- Mot de passe et identifiants SQL.
- Jeton TMDB privé.
- Cookies, clés de session ou tokens d'accès.

## Incident potentiel déjà identifié

Un jeton TMDB Bearer a été collé en dur dans une maquette HTML partagée pour le projet. S'il s'agissait d'un vrai jeton, il faut le révoquer/renouveler depuis le fournisseur, puis le charger côté serveur. Ne pas le recopier dans ce dépôt.

## Si un secret a déjà été exposé

1. Révoquer ou renouveler le secret auprès du service concerné.
2. Mettre à jour la variable dans l'hébergement.
3. Vérifier les logs et l'historique Git.
4. Ne pas considérer une suppression du fichier comme suffisante : l'ancien secret peut rester dans l'historique.

## Git

Le fichier `.gitignore` exclut `.env`. Garder `.env.example` avec les noms de variables et des valeurs vides.

## Application

- Valider les entrées.
- Échapper les sorties HTML.
- Protéger les formulaires contre CSRF.
- Utiliser des requêtes préparées.
- Vérifier l'autorisation des routes privées.
- Désactiver le mode debug en production.
- Ne jamais journaliser les en-têtes d'authentification.
