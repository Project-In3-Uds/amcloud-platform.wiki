# Scripts de Déploiement et d’Administration — amcloud-platform

Le dossier `scripts/` centralise tous les scripts Bash nécessaires au déploiement, à la supervision et à la préparation de l’environnement pour la plateforme amcloud-platform.  
Chaque script répond à un besoin particulier : vérification des services, déploiement global ou unitaire, préparation de la machine, etc.

---

## 1. check-services.sh — Vérification de l’état des services

Ce script permet de vérifier rapidement si les principaux services de la plateforme sont actifs sur les ports attendus.

**Fonctionnement :**
- Définit une liste de ports à surveiller (par ex. 8080, 8081, etc.).
- Pour chaque port, il utilise la commande `ss` pour s’assurer qu’un service écoute bien.
- Affiche pour chaque port si le service est actif ou non.

**Exemple d’utilisation :**
```bash
./scripts/check-services.sh
```

**Extrait :**
```bash
PORTS=(8080 8081 8082 8083 8084 5432)
for port in "${PORTS[@]}"; do
  check_port "$port"
done
```

---

## 2. deploy-all.sh — Déploiement global de la plateforme

Ce script orchestre le déploiement de tous les services de la plateforme en appelant successivement les scripts de déploiement unitaire de chaque service (ex : deploy-billing.sh, deploy-iam.sh…).

**Fonctionnement :**
- Liste les services à déployer.
- Pour chaque service, cherche le script correspondant (`deploy-[service].sh`) et l’exécute.
- Stoppe tout si le déploiement d’un service échoue.

**Exemple d’utilisation :**
```bash
./scripts/deploy-all.sh
```

**Extrait :**
```bash
SERVICES=("config-server" "gateway" "postgres" "iam" "reservation" "billing" "notification" "invitation")
for service in "${SERVICES[@]}"; do
  deploy_service "$service"
done
```

---

## 3. deploy-[service].sh — Déploiement individuel d’un service

Pour chaque service de la plateforme (billing, iam, reservation, etc.), un script dédié permet de :

- Charger les variables d’environnement propres au service (depuis `env/.env.[service]`).
- Vérifier la présence de credentials nécessaires (ex : GITHUB_USERNAME, GITHUB_TOKEN).
- Cloner ou mettre à jour le dépôt Git du service.
- Générer un fichier Maven settings.xml si besoin.
- Compiler le backend du service via Maven si ce n’est pas déjà fait.
- Lancer l’application (en s’assurant qu’elle ne tourne pas déjà).
- Loguer la sortie dans un fichier de logs spécifique.

**Services concernés :**
- deploy-billing.sh
- deploy-iam.sh
- deploy-reservation.sh
- deploy-gateway.sh
- deploy-notification.sh
- deploy-invitation.sh
- deploy-config-server.sh
- deploy-postgres.sh

**Exemple générique d’utilisation :**
```bash
./scripts/deploy-billing.sh
```

**Points d’attention :**
- Nécessite que le fichier d’environnement pour le service existe et soit bien configuré.
- Les credentials GitHub doivent être valides pour le clone privé.
- Le script vérifie que le service n’est pas déjà lancé avant de le démarrer.

**Extrait type :**
```bash
SERVICE_NAME=billing
ENV_FILE="$HOME/amcloud-platform/env/.env.$SERVICE_NAME"
...
git clone -b "$BRANCH" "https://$GITHUB_USERNAME:$GITHUB_TOKEN@github.com/Project-In3-Uds/amcloud-$SERVICE_NAME.git" "$CLONE_DIR"
...
nohup java -jar target/*.jar > "$CLONE_DIR/$SERVICE_NAME.log" 2>&1 &
```

---

## 4. setup-prerequis.sh — Préparation de la machine

Ce script prépare l’environnement système pour accueillir la plateforme :  
mise à jour du système, installation de Java, Git, Maven, utilitaires, Node.js (optionnel), Docker (optionnel).

**Fonctionnement :**
- Met à jour les paquets du système.
- Installe Java 17 (OpenJDK), Git, Maven, curl, wget, unzip.
- Demande à l’utilisateur s’il souhaite installer Node.js et Docker, puis procède selon la réponse.
- Affiche la version des outils installés pour vérification.

**Exemple d’utilisation :**
```bash
./scripts/setup-prerequis.sh
```

**Extrait :**
```bash
sudo apt install -y openjdk-17-jdk git maven curl wget unzip
# Optionnel : installation de Node.js
# Optionnel : installation de Docker
```

---

## Conseils d’utilisation

- Rends les scripts exécutables si besoin :  
  ```bash
  chmod +x scripts/*.sh
  ```
- Exécute toujours `setup-prerequis.sh` sur une machine fraîche avant tout déploiement.
- Pour déployer tout ou partie de la plateforme, privilégie d’abord les scripts unitaires pour tester, puis `deploy-all.sh` pour un déploiement complet.
- Vérifie les logs générés dans chaque dossier de service pour diagnostiquer d’éventuels problèmes.

## Pour aller plus loin

- Voir la page [[Environnements (.env)]] pour les bonnes pratiques de configuration des variables d’environnement.
- Pour comprendre la structure Docker : [[Docker]]
- Pour l’orchestration multi-services : [[Déploiement avec Docker Compose]]

---

N’hésite pas à enrichir cette page au fil des évolutions de la plateforme et de ses scripts.