# Gestion des fichiers d’environnement (`env/`) — amcloud-platform

Le dossier `env/` centralise tous les fichiers de variables d’environnement utilisés par les différents services de la plateforme amcloud-platform.  
Chaque service dispose de son propre fichier `.env`, ce qui facilite la gestion, la sécurité et la personnalisation des configurations.

---

## Structure du dossier `env/`

```
env/
├── .env.billing
├── .env.reservation
├── .env.iam
├── .env.gateway
├── .env.notification
├── .env.invitation
├── .env.config-server
├── .env.postgres
```

- Chaque fichier correspond à un service.
- La convention est `.env.[service]` pour une identification rapide.
- Ces fichiers sont montés automatiquement dans les containers via `docker-compose.yml`.

---

## Rôle et fonctionnement

- **Séparation des configurations** : chaque service a ses propres variables d’environnement (ex : ports, credentials, secrets, URLs, etc.), ce qui évite les conflits et facilite les évolutions.
- **Sécurité** : les secrets et tokens ne sont pas versionnés dans le code source mais stockés dans ces fichiers, qui doivent rester privés.
- **Interopérabilité** : les fichiers `.env` sont compatibles avec la plupart des outils d’orchestration (Docker, Compose, CI/CD).

---

## Exemple de fichier `.env.billing`

```
SPRING_PROFILES_ACTIVE=prod
BILLING_DB_HOST=postgres
BILLING_DB_PORT=5432
BILLING_DB_USER=amcloud
BILLING_DB_PASSWORD=supersecret
JWT_SECRET=uneValeurTresSecrete
GITHUB_USERNAME=mon-username
GITHUB_TOKEN=ghp_xxxxxxxx
```

> ⚠️ N’utilisez jamais les vrais secrets dans les exemples !

---

## Utilisation dans Docker Compose

Dans le fichier `docker-compose.yml`, chaque service référence son propre fichier `.env` grâce à la directive `env_file` :

```yaml
services:
  billing:
    build: ./docker/billing
    env_file:
      - ./env/.env.billing
    ports:
      - "8083:8083"
    ...
```

---

## Bonnes pratiques

- **Ne versionnez jamais de secrets sensibles dans le dépôt** (ajoutez `/env/*.env*` à `.gitignore`).
- Utilisez des valeurs différentes pour chaque environnement (développement, test, production).
- Documentez chaque variable dans le wiki ou dans un fichier README dans le dossier `env/`.
- Mettez à jour les fichiers `.env` à chaque ajout d’une nouvelle variable ou service.

---

## Pour aller plus loin

- Pour la configuration des services, voir [[Scripts]]
- Pour l’orchestration multi-services, voir [[Déploiement avec Docker Compose]]
- Pour la structure des images, voir [[Docker]]

---

