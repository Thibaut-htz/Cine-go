# 03 — Installation et configuration

## Prérequis à valider

- Version PHP compatible avec le framework actuel.
- Extensions PHP nécessaires au projet et à la communication HTTPS.
- MySQL ou MariaDB.
- HTTPS en production.
- Accès au panneau HeiwaStream.

## Installation

1. Cloner le dépôt.
2. Déployer le code dans un environnement de développement.
3. Définir les variables de `.env.example` dans l'environnement serveur.
4. Configurer la base de données.
5. Déclarer le domaine réel dans le panneau HeiwaStream.
6. Effectuer la vérification du domaine si le fournisseur l'exige.
7. Tester les appels API côté serveur.
8. Valider le lecteur sur le domaine autorisé.

## En local

Le tutoriel fourni indique qu'il est possible de déclarer `localhost` pour les essais si le panneau le permet. Le comportement du lecteur et ses éventuelles publicités peuvent différer tant que le domaine de production n'est pas vérifié.

## Contrôles obligatoires

- Le site fonctionne en HTTPS en production.
- Le fichier `.env` n'est pas servi par le serveur web.
- La clé privée n'est jamais présente dans le HTML, le JavaScript ou les réponses publiques.
- Les erreurs PHP détaillées sont désactivées en production.
- Les logs ne contiennent pas les valeurs secrètes.
