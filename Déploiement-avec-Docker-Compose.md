# Déploiement avec Docker Compose — amcloud-platform

Le fichier `docker-compose.yml` est au cœur de l’orchestration multi-services de la plateforme amcloud-platform.  
Il permet de lancer facilement tous les services nécessaires (API, bases de données, serveurs de configuration, etc.) dans des containers isolés, tout en gérant leurs dépendances et leurs variables d’environnement.

---

## Rôle de `docker-compose.yml`

- Définir tous les services de la plateforme, leur image ou build, leurs ports, leurs variables d’environnement, leurs volumes, etc.
- Lancer ou arrêter tous les services d’un coup, pour simplifier le développement, les tests ou le déploiement.
- Gérer les liens et la communication réseau entre les services (ex : API ↔ base de données).
- Injecter automatiquement les fichiers d’environnement propres à chaque service via la directive `env_file`.

---

## Exemple de structure de `docker-compose.yml`

```yaml
version: "3.8"

services:
  billing:
    build: ./docker/billing
    env_file:
      - ./env/.env.billing
    ports:
      - "8083:8083"
    depends_on:
      - postgres

  reservation:
    build: ./docker/reservation
    env_file:
      - ./env/.env.reservation
    ports:
      - "8084:8084"
    depends_on:
      - postgres

  iam:
    build: ./docker/iam
    env_file:
      - ./env/.env.iam
    ports:
      - "8081:8081"
    depends_on:
      - postgres

  gateway:
    build: ./docker/gateway
    env_file:
      - ./env/.env.gateway
    ports:
      - "8080:8080"
    depends_on:
      - billing
      - reservation
      - iam

  config-server:
    build: ./docker/config-server
    env_file:
      - ./env/.env.config-server
    ports:
      - "8888:8888"

  notification:
    build: ./docker/notification
    env_file:
      - ./env/.env.notification
    ports:
      - "8085:8085"
    depends_on:
      - postgres

  invitation:
    build: ./docker/invitation
    env_file:
      - ./env/.env.invitation
    ports:
      - "8086:8086"
    depends_on:
      - postgres

  postgres:
    image: postgres:15
    env_file:
      - ./env/.env.postgres
    ports:
      - "5432:5432"
    volumes:
      - postgres-data:/var/lib/postgresql/data

volumes:
  postgres-data:
```

---

## Points importants

- **build:** indique le chemin vers le Dockerfile du service.
- **env_file:** référence le fichier d’environnement spécifique au service, centralisé dans `env/`.
- **depends_on:** définit l’ordre de démarrage pour respecter les dépendances entre services.
- **volumes:** permet, par exemple, de persister les données Postgres d’un redémarrage à l’autre.

---

## Commandes de base

- Lancer tous les services :
  ```bash
  docker-compose up -d
  ```
- Arrêter tous les services :
  ```bash
  docker-compose down
  ```
- Voir les logs de tous les services :
  ```bash
  docker-compose logs -f
  ```
- Rebuilder une image après modification du code ou Dockerfile :
  ```bash
  docker-compose build [nom_service]
  ```

---

## Bonnes pratiques

- Toujours vérifier que les fichiers `.env` sont à jour et correctement renseignés avant de lancer `docker-compose`.
- Utiliser des volumes nommés pour la persistance des données critiques (base de données).
- Nettoyer régulièrement les containers, images et volumes inutilisés pour libérer de l’espace disque.

---

## Pour aller plus loin

- Voir la page [[Environnements (.env)]] pour la gestion des variables d’environnement.
- Voir la page [[Docker]] pour la construction des images.
- Voir la page [[Scripts]] pour l’automatisation du déploiement.

---