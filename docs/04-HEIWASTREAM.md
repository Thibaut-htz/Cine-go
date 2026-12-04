# 04 — Intégration HeiwaStream

Documentation de référence : https://heiwastream.fr/docs/api-tutoriel

## Éléments connus du tutoriel communiqué

- Une clé API privée identifiée par un préfixe de type `hs_`.
- Un identifiant de site de type `pk_`, fourni depuis la section Mes sites. Le préfixe `site=` affiché dans la chaîne de copie ne fait pas partie de l'identifiant lui-même, selon les indications reçues.
- Le domaine doit être déclaré dans Mes sites et peut devoir être prouvé/vérifié.
- Le tutoriel décrit les nouveautés, les fiches de titres, la disponibilité, les avis et l'intégration du lecteur.
- Une durée de cache d'une heure est indiquée pour les fiches de titres.

## Variables

| Variable | Rôle | Sensibilité |
|---|---|---|
| `HEIWA_API_KEY` | Clé privée d'API | Secret |
| `HEIWA_SITE_ID` | Identifiant de site | À traiter comme configuration non publique jusqu'à confirmation |
| `HEIWA_WEBHOOK_MDP` | Secret distinct pour authentifier le webhook | Secret |
| `HEIWA_CACHE_TTL` | TTL des fiches | Non secret |

Ne pas utiliser le secret du webhook comme clé API. Ne pas réutiliser un même secret pour plusieurs usages.

## Opérations nécessaires

1. Récupérer les nouveautés.
2. Charger une fiche de titre.
3. Vérifier la disponibilité.
4. Préparer le lecteur selon les instructions du fournisseur.
5. Lire ou publier les avis si l'API le permet.

## Contrat API à compléter

Les routes exactes, méthodes HTTP, en-têtes, paramètres, structures JSON, erreurs, pagination et limites de requêtes ne sont pas confirmés dans les extraits techniques disponibles. Ils doivent être copiés depuis la documentation officielle avant de coder le client.

Pour chaque endpoint, documenter :
- méthode et URL exacte ;
- en-têtes requis ;
- paramètres de chemin et de requête ;
- exemple de réponse anonymisé ;
- codes d'erreur ;
- politique de cache ;
- date de vérification.

Aucune URL d'endpoint n'est inventée dans ce dépôt.

## Cache

Le tutoriel mentionne 1 heure pour les fiches, soit 3600 secondes. Cette valeur est proposée par défaut et configurable. Ne pas appliquer arbitrairement ce TTL aux disponibilités, nouveautés ou avis.
