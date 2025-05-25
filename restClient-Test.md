# Dossier `resClienttest` — Tests clients des services

Le dossier `resClienttest` centralise tous les fichiers de tests clients pour chaque service de la plateforme amcloud-platform.  
Il permet de valider le bon fonctionnement des API et interactions entre services depuis le point de vue d’un client externe (tests d’intégration, tests fonctionnels, etc.).

---

## Structure du dossier

```
resClienttest/
├── billing/
│   ├── test_billing_api.http
│   └── ...
├── reservation/
│   ├── test_reservation_api.http
│   └── ...
├── iam/
│   ├── test_iam_api.http
│   └── ...
├── gateway/
│   ├── test_gateway_api.http
│   └── ...
├── notification/
│   └── ...
├── invitation/
│   └── ...
├── config-server/
│   └── ...
```

- **Chaque sous-dossier** correspond à un service de la plateforme.
- **Chaque fichier** contient des scénarios de test API (requêtes HTTP, scripts automatisés, etc.) propres à ce service.

---

## Contenu typique d’un fichier de test

Un fichier de test peut inclure :
- Des requêtes HTTP (GET, POST, PUT, DELETE) vers les endpoints du service ciblé.
- Des jeux de données pour valider les différents cas d’utilisation (succès, erreurs, accès non autorisé, etc.).
- Des scripts ou outils (ex : fichiers `.http` pour VSCode/REST Client, scripts Postman, fichiers pytest, etc.).
- Des assertions sur les réponses attendues.

---

## Objectifs

- **Centraliser les tests d’intégration** pour tous les services.
- **Faciliter la validation automatique** (CI/CD) ou manuelle via des outils comme REST Client, Postman ou cURL.
- **Documenter les cas d’usage majeurs** des APIs de chaque service.

---

## Bonnes pratiques

- Gardez les fichiers de test à jour lors de toute évolution des endpoints ou de la logique métier.
- Nommez clairement chaque fichier et chaque scénario pour faciliter la compréhension et la maintenance.
- Documentez les prérequis pour lancer certains tests (ex : authentification, variables d’environnement spécifiques).
- Ajoutez un README dans chaque sous-dossier pour détailler l’organisation des tests si nécessaire.

---

## Pour aller plus loin

- Voir [[Guide de Démarrage Rapide]] pour initialiser la plateforme avant de lancer les tests.
- Voir [[Scripts]] pour l’automatisation du déploiement et de l’exécution des tests.
- Voir [[Architecture Générale]] pour mieux comprendre les flux entre services.

---

