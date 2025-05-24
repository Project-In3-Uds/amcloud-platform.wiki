# Docker — amcloud-platform

Le dossier `docker/` contient tous les Dockerfiles nécessaires à la construction des images Docker pour chaque service de la plateforme amcloud-platform.  
Chaque sous-dossier correspond à un service (billing, reservation, iam, gateway, etc.) et possède un Dockerfile structuré de façon homogène.

---

## Structure du dossier `docker/`

```
docker/
├── iam/
│   └── Dockerfile
├── gateway/
│   └── Dockerfile
├── reservation/
│   └── Dockerfile
├── billing/
│   └── Dockerfile
├── notification/
│   └── Dockerfile
├── invitation/
│   └── Dockerfile
├── config-server/
│   └── Dockerfile
└── postgres/
    └── Dockerfile
```

Chaque `Dockerfile` (hors postgres) est organisé selon le même schéma, facilitant la maintenance et l’automatisation.

---

## Exemple de Dockerfile pour un service Java Spring Boot

```dockerfile
# Utilise une image de base OpenJDK
FROM openjdk:17-jdk-slim

# Définit le répertoire de travail dans le conteneur
WORKDIR /app

# Copie le JAR généré dans le conteneur
COPY target/config-server-0.0.1-SNAPSHOT.jar app.jar

# Expose le port utilisé par le service (à adapter selon le service)
EXPOSE 8888

# Variables d'environnement (à décommenter/adapter si besoin)
# ENV SPRING_PROFILES_ACTIVE=prod

# Commande de lancement
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Points communs à tous les Dockerfiles de services** :
- Basés sur l’image officielle `openjdk:17-jdk-slim` pour garantir la compatibilité avec Java 17.
- Le répertoire de travail est `/app` pour tous les services.
- Le JAR compilé est copié dans le conteneur sous le nom `app.jar`.
- Le port exposé est spécifique à chaque service (par exemple, 8888 pour config-server, 8081 pour gateway…).
- La commande de lancement démarre l’application Spring Boot avec :  
  `ENTRYPOINT ["java", "-jar", "app.jar"]`

---

## Particularité du service Postgres

Le sous-dossier `postgres/` contient généralement un Dockerfile adapté à la base de données, souvent basé sur l’image officielle postgres, ou alors des scripts de configuration personnalisés.

---

## Bonnes pratiques

- Toujours reconstruire l’image Docker après modification du code ou du Dockerfile :
  ```bash
  docker build -t amcloud-billing ./docker/billing
  ```
- Les variables d’environnement critiques sont injectées lors du lancement via les fichiers `.env` (voir [[Environnements (.env)]] et docker-compose).
- Pour lancer les services en local ou en CI/CD, privilégier l’utilisation de `docker-compose` (voir [[Déploiement avec Docker Compose]]).

---

## Pour aller plus loin

- Voir la page [[Déploiement avec Docker Compose]] pour l’orchestration multi-services.
- Pour la gestion des variables d’environnement et fichiers `.env` : [[Environnements (.env)]]

---

N’hésite pas à adapter chaque Dockerfile selon les besoins particuliers de chaque service (ports, JAR, profils Spring, etc.).