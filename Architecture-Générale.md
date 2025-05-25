# Architecture Générale — amcloud-platform

Cette page décrit l’architecture principale de la plateforme amcloud-platform.  
L’objectif est d’offrir une vue d’ensemble des composants, de leurs interactions et des choix techniques structurants.

---

## Vue d’ensemble

amcloud-platform est une plateforme modulaire basée sur une architecture **microservices**.  
Chaque service est indépendant, déployable séparément, et communique avec les autres via des APIs ou des files d’échange.

### Principaux composants

| Service           | Rôle principal                                                     |
|-------------------|--------------------------------------------------------------------|
| **gateway**       | Point d’entrée unique de la plateforme, fait office de reverse proxy et de routeur d’API. |
| **iam**           | Gestion des utilisateurs, authentification, autorisation (Identity & Access Management). |
| **billing**       | Gestion de la facturation, suivi et génération des paiements.      |
| **reservation**   | Gestion des réservations et des ressources réservables.            |
| **notification**  | Envoi des notifications (email, SMS, etc.) aux utilisateurs.       |
| **invitation**    | Gestion des invitations et onboarding d’utilisateurs.              |
| **config-server** | Centralisation et distribution de la configuration pour tous les services. |
| **postgres**      | Base de données principale, utilisée par l’ensemble des services.  |

---

## Schéma logique simplifié

```
 [ Utilisateur ]
        |
     [gateway]
        |
   +----+----+----------+----------+----------+---------+
   |         |          |          |          |         |
[iam]   [billing] [reservation] [notification] [invitation]
   |         |          |          |          |
   +---------+----------+----------+----------+
                     |
                [postgres]
            (base de données)
```

- **gateway** relaie toutes les requêtes entrantes vers les bons services internes.
- Chaque microservice a accès à la base de données Postgres (schémas séparés ou communs selon les besoins).
- Le **config-server** fournit la configuration centralisée à chaque service au démarrage.
- **notification** et **invitation** peuvent s’interfacer avec des services externes (email, SMS...).

---

## Communication inter-services

- **HTTP REST** (principalement, via gateway)
- **Variables d’environnement** pour la configuration, injectées par Docker/Docker Compose
- **Logs** centralisés dans les containers (consultables via Docker ou scripts)

---

## Points clés de conception

- **Isolation** : chaque service peut évoluer et être déployé indépendamment.
- **Scalabilité** : possibilité d’ajouter des instances de chaque service selon la charge.
- **Sécurité** : IAM centralisé, communications internes non exposées à l’extérieur sauf via gateway.
- **Automatisation** : scripts Bash pour le déploiement, orchestration Docker Compose.

---

## Pour aller plus loin

- Voir [[Docker]] pour la structure des images de chaque service.
- Voir [[Déploiement avec Docker Compose]] pour l’orchestration multi-services.
- Voir [[Environnements (.env)]] pour la gestion de la configuration.
- Voir [[Scripts]] pour l'automatisation du déploiement.

---

N’hésitez pas à adapter ce schéma selon l’évolution de vos besoins et de l’architecture de la plateforme.

