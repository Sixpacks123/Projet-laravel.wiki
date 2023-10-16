# Projet Laravel avec Docker

## Présentation

Ce projet utilise Docker pour faciliter le déploiement et le développement d'une application Laravel qui s'exécute sur un serveur PHP Apache et utilise une base de données PostgreSQL.

## Structure

- **database Service**:
  - Utilise l'image `postgres` pour démarrer un conteneur PostgreSQL.
  - Stocke les données de la base dans un volume pour garantir leur persistance.

- **php-apache Service**:
  - Utilise un `Dockerfile` situé dans le répertoire `./php` pour créer une image personnalisée.
  - Se connecte à la base de données PostgreSQL à travers le service `database`.

## Comment démarrer

1. **Démarrer les conteneurs**:
   ```bash
   docker-compose up -d
   ```
2. **Accéder au shell d'un conteneur**:
   ```bash
   docker exec -it php_apache /bin/bash
   ```

## Choix techniques

 - PostgreSQL: Une base de données robuste, choisie pour sa fiabilité et sa facilité d'utilisation avec Laravel.
 - PHP Apache: Au lieu d'utiliser une image préconstruite, une image personnalisée offre un contrôle total sur les extensions PHP et autres       dépendances.
 - Volumes: Pour faciliter le développement et garantir la persistance des données.
 - Dépendances: Gérées par Composer (pour PHP) et npm (pour JavaScript).
 - Port Mapping: Pour un accès facile pendant le développement.
