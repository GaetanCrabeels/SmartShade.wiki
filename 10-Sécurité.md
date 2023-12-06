# Sécurité

## Analyse de sécurité

### Base de données Firebase :

* Règles de sécurité Firebase :

  * Risque : L'accès non autorisé à la base de données.
  * Contre-mesure : Mise en place de règles d'accès aux données de l'application

* Sécurité des données :

  * Risque : Risque de fuite d'informations sensibles.
  * Contre-mesure : Les données sensibles tel que le mot de passe est hashé et les utilisateurs n'ont accès qu'à certaines données.

* Chiffrement des données en transit :

  * Risque : Intercepter les communications entre l'application et Firebase.
  * Contre-mesure : Utilisation d'HTTPS

* Gestion des erreurs :

  * Risque : Révéler des informations sensibles dans les messages d'erreur.
  * Contre-mesure : Les messages d'erreurs sont personnalisés afin de n'afficher que les informations nécessaires et non sensibles.

* Attaques par déni de service (DDoS) :

  * Risque : Des attaquants pourraient tenter de rendre le serveur indisponible.
  * Contre-mesure : Aucune actuellement en plus que celles déjà implémentées par Firebase.

En plus de cela, firebase permet d'ajouter de l'autentification à deux facteurs ainsi qu'une vérification par mail lors de la création de comptes et de n'autoriser que certains domaines. Ces ajouts n'ont pas encore été implémentés car nous sommes encore en phase de testing et utilisons des fausses adresses email.

