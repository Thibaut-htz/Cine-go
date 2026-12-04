# CinéGo — projet

Plateforme de découverte et de consultation de films, avec intégration du fournisseur HeiwaStream.

> État du dépôt : documentation initiale et cadrage technique. Les fonctionnalités ne sont pas déclarées opérationnelles tant qu'elles n'ont pas été développées et testées.

## Documentation

- [Présentation](docs/01-PRESENTATION.md)
- [Architecture PHP MVC](docs/02-ARCHITECTURE.md)
- [Installation et configuration](docs/03-INSTALLATION.md)
- [Intégration HeiwaStream](docs/04-HEIWASTREAM.md)
- [Webhooks](docs/05-WEBHOOKS.md)
- [Base de données](docs/06-DONNEES.md)
- [Sécurité et secrets](docs/07-SECURITE.md)
- [Déploiement](docs/08-DEPLOIEMENT.md)
- [Feuille de route](docs/09-ROADMAP.md)

## Configuration

Toutes les variables attendues sont listées dans `.env.example`. Les vraies valeurs doivent être stockées dans l'environnement serveur ou dans un gestionnaire de secrets — jamais dans Git, même si le dépôt est privé.

## Références

- Application : https://cinego.sanna.studio/
- Documentation HeiwaStream : https://heiwastream.fr/docs/api-tutoriel

## État de la documentation API

Les noms de variables et les flux fonctionnels connus sont documentés. Les endpoints exacts, les paramètres et les schémas de réponses doivent être vérifiés dans la documentation officielle avant l'implémentation. Aucune route d'API n'est inventée.
