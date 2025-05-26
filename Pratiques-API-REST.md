Pratiques REST adoptées dans le projet Amcloud

Cette documentation récapitule les principes REST appliqués dans le cadre de la plateforme SaaS Amcloud.


---

1. Architecture RESTful par microservice

Chaque service backend est indépendant et expose sa propre API REST.

Les services sont accessibles via des routes centralisées par Spring Cloud Gateway.

Le respect des normes REST permet une cohérence dans les URI, les verbes HTTP et la sémantique des opérations.



---

2. Méthodes HTTP standards

Opération	Méthode	Exemple URI

Récupération	GET	/reservations/{id}
Création	POST	/auth/login
Modification	PUT	/users/{id}
Suppression	DELETE	/invitations/{id}



---

3. Structure des URI

Utilisation de ressources explicites : /users, /reservations, /subscriptions

Hiérarchisation logique : /users/{userId}/reservations

URI courts, clairs, sans verbe : on utilise les verbes HTTP pour les actions



---

4. Séparation des responsabilités

IAM : Authentification et gestion utilisateur

Billing : Abonnements et paiement

Reservation : Gestion des réservations

Notification, Invitation, etc. : Services spécifiques avec API dédiée



---

5. Sécurité JWT

Authentification via JWT

Le token est généré par le service IAM (via sa clé privée RSA)

Les autres services vérifient la signature grâce à amcloud-security-shared



---

6. Codes HTTP normalisés

Code	Signification	Utilisation typique

200	OK	Réponse avec données
201	Created	Résource créée
204	No Content	Suppression réussie
400	Bad Request	Données invalides
401	Unauthorized	Token manquant/invalide
404	Not Found	Ressource inexistante
500	Internal Server Error	Erreur backend



---

7. Format d'échange : JSON

Toutes les requêtes/les réponses utilisent le format JSON

Géré automatiquement via Spring Boot (Jackson)



---

8. Validation des entrées

Validation avec @Valid, @NotNull, @Size, etc.

Erreurs renvoyées sous forme JSON claires



---

9. Centralisation de la config

Chaque service charge sa configuration via le Spring Cloud Config Server

Les configurations contiennent les URI de la base, la clé publique JWT, etc.



---

10. Possibilités futures

Intégration de Swagger/OpenAPI pour la documentation automatique

Support HATEOAS à envisager



---

Conclusion

Cette architecture REST permet une communication claire, normalisée et sécurisée entre les services, favorisant l'évolution indépendante des composants tout en respectant les standards modernes du développement cloud.

