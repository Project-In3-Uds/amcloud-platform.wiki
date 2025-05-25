# Déploiement sur Azure — amcloud-platform

Cette page explique les grandes étapes pour déployer la plateforme amcloud-platform sur Microsoft Azure, en utilisant les services de conteneurisation et les principes CI/CD modernes.

---

## 1. Prérequis Azure

- Un abonnement Azure actif
- Azure CLI installé et connecté (`az login`)
- Un groupe de ressources créé (`az group create ...`)
- Un registre de conteneurs Azure (ACR) pour stocker les images Docker

---

## 2. Construction et push des images Docker sur Azure Container Registry (ACR)

1. **Créer un registre ACR si besoin :**
   ```bash
   az acr create --resource-group <resource-group> --name <acr-name> --sku Basic
   ```

2. **Connexion au registre :**
   ```bash
   az acr login --name <acr-name>
   ```

3. **Tag et push de chaque image :**
   ```bash
   docker tag amcloud-billing <acr-name>.azurecr.io/amcloud-billing:latest
   docker push <acr-name>.azurecr.io/amcloud-billing:latest
   # Répéter pour chaque service
   ```

---

## 3. Déploiement avec Azure Container Instances (ACI) ou Azure Kubernetes Service (AKS)

**Option 1 : Azure Container Instances (ACI) (Simple, pour test/démo)**
- Lancer un container :
  ```bash
  az container create \
    --resource-group <resource-group> \
    --name amcloud-billing \
    --image <acr-name>.azurecr.io/amcloud-billing:latest \
    --cpu 1 --memory 2 \
    --env-file ./env/.env.billing \
    --ports 8083
  ```
- Répéter pour chaque service.

**Option 2 : Azure Kubernetes Service (AKS) (Production/Scalabilité)**
- Créer un cluster AKS :
  ```bash
  az aks create --resource-group <resource-group> --name <aks-name> --node-count 3 --generate-ssh-keys
  ```
- Connecter AKS à ACR :
  ```bash
  az aks update -n <aks-name> -g <resource-group> --attach-acr <acr-name>
  ```
- Déployer via des fichiers manifests YAML (Deployment, Service, Secret, ConfigMap) pour chaque composant de la plateforme.

---

## 4. Variables d’environnement et secrets

- Utilisez les fichiers `.env` pour injecter la configuration dans chaque container (voir [[Environnements (.env)]]).
- Pour AKS, privilégiez les `Secret` ou Azure Key Vault pour les informations sensibles.

---

## 5. Supervision et maintenance

- Utilisez Azure Monitor et Log Analytics pour le suivi et l’alerte des containers.
- Pensez à automatiser les mises à jour et déploiements via Azure DevOps ou GitHub Actions.

---

## Ressources utiles

- [Documentation Azure Container Registry](https://learn.microsoft.com/azure/container-registry/)
- [Documentation Azure Container Instances](https://learn.microsoft.com/azure/container-instances/)
- [Documentation Azure Kubernetes Service](https://learn.microsoft.com/azure/aks/)
- [[Guide de Démarrage Rapide]]
- [[Déploiement avec Docker Compose]]
- [[Environnements (.env)]]

---

> **Astuce** : Utilisez des pipelines CI/CD (GitHub Actions, Azure DevOps) pour automatiser les builds, tests et déploiements sur Azure.