# Bienvenue sur le Wiki de amcloud-platform

Ce wiki documente l’architecture, les composants et l’utilisation du projet amcloud-platform.  
Vous trouverez ici des guides pour démarrer, comprendre la structure du dépôt, et approfondir chaque module.

## Structure Générale du Dépôt

| Dossier/Fichier           | Rôle                                                                                   |
|--------------------------|----------------------------------------------------------------------------------------|
| `scripts/`               | Contient des scripts Bash pour déployer individuellement ou globalement chaque service de la plateforme (`deploy-*.sh`). Un script de vérification (`check-services.sh`) permet aussi de contrôler l’état des services. |
| `docker/`                | Héberge les Dockerfiles pour le build de chaque composant/service (IAM, gateway, reservation, billing, notification, invitation, config-server, postgres). Chaque sous-dossier correspond à un service. |
| `env/`                   | Contient tous les fichiers d’environnement des services, sous la forme `.env.[service]`. Ces fichiers définissent les variables d’environnement montées dans les containers via `docker-compose`. |
| `docker-compose.yml`     | Fichier de composition Docker permettant d’orchestrer et lancer l’ensemble des services définis dans le projet. |
| `...`                    | Les autres fichiers et dossiers du dépôt (ex : code source, configuration, documentation, etc.). |

## Pourquoi cette organisation ?

- **scripts/** : Automatisation du déploiement, facilite l’installation et la maintenance de chaque service indépendamment ou globalement.
- **docker/** : Centralisation des instructions de build Docker pour chaque service, simplifie la gestion des images et la reproductibilité des environnements.
- **env/** : Séparation claire des variables d’environnement pour chaque service, ce qui assure une meilleure gestion de la configuration et la sécurité, tout en facilitant le déploiement avec Docker.
- **docker-compose.yml** : Permet de lancer toute la plateforme localement ou en CI/CD de façon cohérente, sans effort manuel de configuration.

## Pages du Wiki

- [[Accueil]] 
- [[Scripts]] — Détail des scripts et comment les utiliser
- [[Docker]] — Structure du dossier docker et explications des Dockerfiles
- [[Environnements (.env)]] — Gestion des variables d’environnement et bonnes pratiques
- [[Pratiques API REST]]
- [[restClient-Test]] - Fichier de test de chaque service
- [[Déploiement avec Docker Compose]] — Comment utiliser `docker-compose.yml`
- [[Azure deployment]]
- [[Architecture Générale]] — Vue d’ensemble des services et de leur interaction
- [[Guide de Démarrage Rapide]] — Premiers pas pour lancer la plateforme
- [[FAQ]] — Questions fréquentes

---

N’hésitez pas à naviguer dans les pages du wiki pour approfondir chaque aspect du projet.