# Guide de Démarrage Rapide — amcloud-platform

Ce guide vous permet de lancer rapidement l’ensemble de la plateforme amcloud-platform sur votre environnement local ou serveur de développement.

---

## 1. Prérequis système

Avant toute chose, assurez-vous que votre machine dispose des outils suivants :

- Ubuntu/Debian (ou compatible)
- Docker & Docker Compose
- Java 17 (OpenJDK)
- Git
- Maven
- curl, wget, unzip

Vous pouvez automatiser l’installation avec le script fourni :

```bash
./scripts/setup-prerequis.sh
```
Suivez les instructions pour installer Node.js et Docker si nécessaire.

---

## 2. Configuration des variables d’environnement

Renseignez les fichiers `.env` pour chaque service dans le dossier `env/`.  
Chaque fichier doit contenir les variables d’environnement spécifiques au service concerné (voir [[Environnements (.env)]] pour plus de détails).

**Exemple** :  
`env/.env.billing`
```
BILLING_DB_HOST=postgres
BILLING_DB_PORT=5432
...
```

---

## 3. Compilation des services (optionnel pour build local)

Si vous souhaitez builder les jars localement avant de créer les images Docker, utilisez les scripts de déploiement spécifiques :

```bash
./scripts/deploy-billing.sh    # pour le service billing
./scripts/deploy-all.sh        # pour tous les services
```

---

## 4. Construction des images Docker

Si vous avez le code source, compilez chaque service avec Maven, puis construisez les images Docker :

```bash
docker-compose build
```

---

## 5. Lancement de la plateforme

Démarrez tous les services et dépendances avec Docker Compose :

```bash
docker-compose up -d
```

Cela lancera tous les containers (API, bases de données, etc.).  
Vérifiez le statut des services avec :

```bash
docker-compose ps
```

---

## 6. Vérification du bon fonctionnement

Utilisez le script de vérification :

```bash
./scripts/check-services.sh
```

Ou consultez les logs :

```bash
docker-compose logs -f
```

Les services doivent être accessibles sur les ports définis dans les fichiers `.env` et `docker-compose.yml`.

---

## 7. Arrêt de la plateforme

Pour tout arrêter proprement :

```bash
docker-compose down
```

---

## Ressources complémentaires

- [[Scripts]] — Automatisation du déploiement
- [[Docker]] — Construction et structure des images
- [[Déploiement avec Docker Compose]] — Orchestration multi-services
- [[Environnements (.env)]] — Gestion des variables d’environnement

---

N’hésitez pas à enrichir ce guide selon vos retours d’expérience ou besoins spécifiques.