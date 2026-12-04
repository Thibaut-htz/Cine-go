# 02 — Architecture PHP MVC

## Décision

Conserver le socle PHP MVC existant. Éviter une réécriture Node.js du site : les exemples Node du tutoriel webhook doivent être adaptés en PHP afin de ne pas multiplier les runtimes inutilement.

## Rôles

| Couche | Responsabilité |
|---|---|
| Routeur | Résolution des routes |
| Contrôleurs | Validation des requêtes et orchestration |
| Modèles | Accès aux données SQL via PDO |
| Services | Client HeiwaStream, cache, normalisation |
| Vues | Rendu HTML et affichage des données déjà préparées |
| Webhook | Authentification et réception des événements |

## Organisation cible indicative

Les chemins exacts devront respecter l'autoloader, les conventions et les noms déjà présents dans le projet source.

```text
controllers/
  ControllerHome.php
  ControllerMovie.php
  ControllerHeiwaWebhook.php
models/
  Movie.php
  Review.php
services/
  HeiwaClient.php
  HeiwaCache.php
views/
  landing/
    viewHome.php
    viewMovie.php
config/
docs/
database/
```

Ne pas créer un deuxième routeur ou un deuxième point d'entrée s'ils existent déjà.

## Flux d'une fiche

1. Le contrôleur valide l'identifiant reçu.
2. Le service vérifie le cache.
3. En cas d'expiration, le client PHP interroge le fournisseur.
4. La réponse est vérifiée, puis normalisée.
5. Le contrôleur transmet un objet ou tableau sûr à la vue.
6. La vue échappe les données avant affichage.

## Gestion des erreurs

Distinguer titre inconnu, indisponibilité, panne réseau, erreur fournisseur, réponse invalide et erreur interne. Les erreurs techniques détaillées ne sont jamais affichées au visiteur.
