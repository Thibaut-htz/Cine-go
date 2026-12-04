# 06 — Données et base SQL

## Prudence avant toute migration

Le schéma SQL de production doit être inspecté avant de créer des tables. Ne pas remplacer une base existante ni supposer que les tables sont vides.

## Entités possibles

| Entité | Usage |
|---|---|
| movies | Métadonnées locales et identifiant externe |
| reviews | Avis locaux, si la gestion locale est nécessaire |
| webhook_events | Suivi des événements et prévention des doublons |
| cache_entries | Cache en base, seulement si un cache fichier ou mémoire n'est pas retenu |

## Décisions à prendre après inspection

- identifiant externe stable ;
- données à conserver localement ;
- relation avis/utilisateur ;
- règles d'unicité et de modération ;
- conservation des webhooks ;
- index utiles.

## Bonnes pratiques

- PDO et requêtes préparées.
- Clés primaires et index explicites.
- Dates stockées en UTC.
- Migrations versionnées et réversibles.
- Éviter la copie inutile de données déjà disponibles chez le fournisseur.
