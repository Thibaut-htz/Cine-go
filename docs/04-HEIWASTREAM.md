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

## Lecteur intégré — exemple confirmé

Le tutoriel fournit l'URL d'intégration suivante pour un film TMDB dont l'identifiant est `550` :

```html
<iframe
  src="https://heiwastream.fr/embed/movie/550?site=pk_16Jed67W5etRWndH"
  allow="autoplay; fullscreen; picture-in-picture"
  allowfullscreen
  style="width:100%; aspect-ratio:16/9; border:0">
</iframe>
```

Pour une série, il faut cibler un épisode précis, par exemple :

```text
/embed/tv/1399/1/2?site=pk_16Jed67W5etRWndH
```

Le chemin `/embed/tv/{tmdb_id}` ouvre le début de la série. Une saison seule n'est pas une adresse valide : fournir saison et épisode.

L'identifiant `pk_16Jed67W5etRWndH` est l'identifiant de site fourni dans le message de configuration. Il est destiné à être placé dans l'URL du lecteur. La clé API privée `hs_...` ne doit jamais être ajoutée à l'iframe ni envoyée au navigateur.

### Paramètres confirmés utiles

- `lang` : `vf`, `vfq`, `vostfr`, `vo`.
- `autoplay=1` : lecture automatique lorsque les conditions du navigateur le permettent ; ajouter `mute=1` est souvent nécessaire.
- `quality` : `high` ou `low`.
- `color`, `text`, `bg`, `progress` : couleurs sans caractère `#`.
- `name` : nom du lecteur.
- `logo` : URL HTTPS du logo.
- `hide` : liste de commandes à masquer, séparées par des virgules.
- `room=0` : désactive la fonction « Regarder ensemble » lorsque la page pilote le lecteur.
- `report=1` : affiche le signalement, mais son enregistrement doit aussi être activé dans le panneau Lecteur.

Les paramètres s'ajoutent avec un seul `?`, puis `&` pour les suivants. Exemple :

```text
https://heiwastream.fr/embed/movie/550?site=pk_16Jed67W5etRWndH&lang=vfq&color=8c52ff&name=CineGo
```

### Conditions d'intégration

- Déclarer le domaine de production dans Mes sites et le faire vérifier.
- Ne pas ajouter d'attribut `sandbox` à l'iframe.
- Ne pas superposer d'élément sur le lecteur.
- Ne pas utiliser `referrerpolicy="no-referrer"` et vérifier l'en-tête Referrer-Policy.
- Autoriser `https://heiwastream.fr` dans `frame-src` si une Content-Security-Policy est utilisée.
- L'iframe doit être visible pour envoyer l'événement `ready`.
- Vérifier le champ `mobile` de la disponibilité avant de promettre la lecture sur téléphone.

Cette intégration iframe seule ne nécessite pas d'exposer la clé API privée. La clé API sera nécessaire uniquement pour les appels serveur documentés dans les autres sections du tutoriel.
