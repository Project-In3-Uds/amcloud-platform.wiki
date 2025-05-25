# FAQ — amcloud-platform

Cette page regroupe les réponses aux questions fréquentes concernant l’utilisation, l’installation et la maintenance de la plateforme amcloud-platform.

---

## 1. Quels sont les prérequis pour installer la plateforme ?

- Système Linux (idéalement Ubuntu/Debian)
- Docker & Docker Compose
- Java 17 (OpenJDK)
- Git
- Maven
- curl, wget, unzip  
Utilisez le script `./scripts/setup-prerequis.sh` pour automatiser l’installation des dépendances.

---

## 2. Où et comment renseigner les variables d’environnement ?

Chaque service possède son fichier dédié dans le dossier `env/` (ex : `.env.billing`, `.env.iam`…).  
Ces fichiers ne sont pas versionnés : il faut les créer ou les compléter manuellement.  
Voir [[Environnements (.env)]] pour plus de détails.

---

## 3. Comment builder et lancer tous les services ?

1. Vérifiez que tous les fichiers `.env` sont correctement renseignés.
2. Construisez les images Docker :
   ```bash
   docker-compose build
   ```
3. Lancez la plateforme :
   ```bash
   docker-compose up -d
   ```

---

## 4. Où consulter les logs des services ?

- Avec Docker Compose :
  ```bash
  docker-compose logs -f
  ```
- Certains scripts de déploiement loguent dans des fichiers spécifiques (ex : `/opt/amcloud/services/amcloud-billing/backend/billing.log`).

---

## 5. Comment vérifier si mes services sont bien démarrés ?

Vous pouvez utiliser :
- Le script :
  ```bash
  ./scripts/check-services.sh
  ```
- Ou la commande Docker Compose :
  ```bash
  docker-compose ps
  ```

---

## 6. Comment arrêter proprement tous les services ?

```bash
docker-compose down
```

---

## 7. Que faire en cas d’erreur de déploiement ou de build ?

- Consultez les logs des services concernés pour identifier l’erreur.
- Vérifiez que les variables d’environnement (.env) sont correctes et complètes.
- Relancez la construction de l’image et le service en question.

---

## 8. Comment ajouter un nouveau service à la plateforme ?

1. Créez le dossier Docker correspondant et un Dockerfile adapté.
2. Ajoutez un fichier `.env.[service]` dans le dossier `env/`.
3. Créez un script de déploiement si nécessaire.
4. Ajoutez le service au `docker-compose.yml`.
5. Documentez-le dans le wiki.

---

## 9. Où trouver la documentation technique ?

Consultez le Wiki du dépôt, avec des pages dédiées :
- [[Guide de Démarrage Rapide]]
- [[Scripts]]
- [[Docker]]
- [[Déploiement avec Docker Compose]]
- [[Environnements (.env)]]
- [[Architecture Générale]]

---

## 10. À qui demander de l’aide ?

- Consultez la documentation du Wiki.
- Ouvrez une issue sur le dépôt GitHub avec un descriptif clair du problème rencontré.

---

N’hésitez pas à enrichir cette FAQ au fil de vos besoins !