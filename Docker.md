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

# Mise en Production de l'Application Laravel avec Docker

Ce guide fournit des recommandations pour mettre en production la configuration Docker et Docker Compose spécifique de votre application Laravel.

## Préparation a faire pour la Production

### 1. Optimisation du Dockerfile

- **Nettoyage des paquets** : Vous avez déjà nettoyé le cache après l'installation des paquets, ce qui est excellent pour réduire la taille de l'image.

- **Utilisateur non-root** : Il est recommandé de ne pas stocker les mots de passe ou autres secrets directement dans le docker-compose.yml. L'utilisation d'un fichier .env pour stocker ces informations et leur référencement dans le fichier compose est préconisée.


### 2. Configuration de Docker Compose

- **Variables d'environnement** : Évitez de stocker le mot de passe de la base de données directement dans le `docker-compose.yml`. Utilisez un fichier `.env` pour stocker les secrets et faites-y référence dans le fichier compose.

- **Volumes pour la persistance** : Vous avez correctement configuré les volumes pour la persistance de la base de données PostgreSQL, ce qui est crucial pour éviter la perte de données.

## Recommandations de Sécurité

### 1. Sécurisez vos services

- **Base de données** : Actuellement, le port 5432 de la base de données est exposé. Dans un environnement de production, il serait préférable de ne pas exposer ce port. Si d'autres services ont besoin d'accéder à la base de données, ils peuvent le faire via le réseau Docker.

### 2. Gestion des secrets

- Vous devez gérer les secrets plus efficacement. Docker offre des fonctionnalités comme Docker Secrets pour stocker et gérer les secrets.

### 3. Mise à jour régulière

- Assurez-vous que les images Docker que vous utilisez (`php:8.2-apache`, `postgres`, etc.) sont régulièrement mises à jour pour bénéficier des derniers correctifs de sécurité.

### 4. Configuration du réseau

- Pour résoudre les problèmes de résolution de noms dans Docker Compose, assurez-vous d'utiliser des dépendances et des alias pour vos services. Cela facilitera la communication entre les conteneurs.

### 5. Activez les logs et la surveillance

- Gardez une trace des accès et des erreurs en configurant et en surveillant les logs de vos conteneurs. Cela aidera à identifier tout comportement suspect ou toute erreur inattendue.



