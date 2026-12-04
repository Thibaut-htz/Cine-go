# 05 — Webhooks HeiwaStream

## Événements connus

Le tutoriel partagé illustre les événements :
- `news` : nouveaux titres ;
- `report` : signalements tranchés.

La structure complète du corps doit être confirmée dans la documentation.

## URL de réception proposée

`https://cinego.sanna.studio/heiwa/webhook`

Cette URL est un exemple cible : elle doit être raccordée au vrai système de routage MVC.

## Authentification

Le tutoriel Node fourni utilise un en-tête Authorization de type Bearer contenant un secret configuré séparément. En PHP :
1. récupérer le corps brut et l'en-tête Authorization ;
2. lire `HEIWA_WEBHOOK_MDP` depuis l'environnement ;
3. comparer avec `hash_equals` ;
4. refuser les appels sans authentification (HTTP 401) ;
5. vérifier que le JSON est valide ;
6. vérifier le type d'événement et la forme des données ;
7. éviter le double traitement des événements répétés ;
8. répondre rapidement.

Exemple minimal de comparaison :

```php
$secret = getenv('HEIWA_WEBHOOK_MDP') ?: '';
$authorization = $_SERVER['HTTP_AUTHORIZATION'] ?? '';

if ($secret === '' || !hash_equals('Bearer ' . $secret, $authorization)) {
    http_response_code(401);
    exit;
}
```

Selon la configuration du serveur web, l'en-tête Authorization peut être transmis différemment. Vérifier l'environnement réel.

## Fiabilité

- HTTPS obligatoire.
- Corps de requête limité en taille.
- Traitement idempotent.
- Journalisation sans secrets.
- Vérifier les mécanismes officiels de retry et les identifiants d'événement disponibles.
