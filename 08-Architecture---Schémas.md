# A. Schémas

##  Structure de l'application

L'application se compose de 5 pages différentes. Elles sont reliées par un bar de navigation inférieure avec les 5 boutons redirigeant vers la bonne page.

<details><summary>Home page</summary>

<br>

![image](https://github.com/Hellisse/SmartShade/assets/75579209/c5ca2533-a428-4a16-9945-4e49fb1deaa3)

</details>

<details><summary>Shutter list</summary>

<br>

![image](https://github.com/Hellisse/SmartShade/assets/75579209/d012ba06-05a8-478b-bc2e-074f45626819)

</details>

<details><summary>User Page</summary>

<br>

![image](https://github.com/Hellisse/SmartShade/assets/75579209/745faeb9-ebe9-48c5-92c0-53e1b097c55b)

</details>
<details><summary>Parameters</summary>

<br>

![image](https://github.com/Hellisse/SmartShade/assets/75579209/0c22f8a2-3f7e-4a05-bab2-a7f198b71982)

</details>
<details><summary>Graphics</summary>

<br>

![image](https://github.com/Hellisse/SmartShade/assets/75579209/3bd3cf98-c00d-4d45-b0be-de5a69580981)

</details>

En plus de cela, si l'utilisateur n'est pas connecté, il est redirigé vers une page de connexion ou de création de compte.


## Schémas utiles : 

### Schéma physique et logique:
![Diagramme vierge](https://github.com/Hellisse/SmartShade/assets/92713802/42c6d60f-6b68-4a19-92c5-6b1bc6342b4e)
### Diagramme de flux :
![Diagramme de flux](https://github.com/Hellisse/SmartShade/assets/92713802/3f603065-8d41-4fc3-b007-8109da32d189)

## Structure de la base de données : 

Nous utilisons firebase comme base de données, une db NoSQL créée par Google. C'est une structure de données JSON. Elles sont organisées avec des nœuds qui chacun représente une collection de données. 
Pour avoir des relations entre nos différentes données nous utilisons des références d'autres données.


Voici l'architecture avec les 5 collections : 

- houses
  - house_id
    - house_name : string
    - house_temperature : int
    - shutter_temperature_delta : int
  - ...

- profiles
  - profile_id_1
    - profile_selection : bool
    - profile_name : string
  - ...

- rooms 
  - roomd_id_1
    - room_name : string
    - shutters_open : bool
  - ...

- shutters
  - shutter_id_1
    - house_id : string
    - room_id : string
    - shutter_mov : bool
    - shutter_name : string
    - shutter_open : bool
    - shutter_room_validation : bool
  - ...

- users
  - user_id
    - email : string
    - fullName : string
    - houseId : string
    - Password : string
    - salt : string
    accountCreated : date
  - ...

## API

Nous utilisons une API externe pour notre application, l'API d'Agromet qui nous permet de récupérer gratuitement les données météo de la station météorologique la plus proche des utilisateurs.

Nous faisons des requêtes ressemblant à cela : `https://agromet.be/fr/agromet/api/v3/get_pameseb_hourly/tsa/18/2023-11-26/2023-11-26/`

De plus, nous avons une API pour la communication entre notre application flutter et la base de données Firebase.

Nous réalisons des requêtes Get, Delete, Post et Put. Voici un exemple de requête dans l'application : 

`DocumentReference houseRef = await db.collection("houses").add({
                  'house_name': 'My House',
                  'house_temperature': 20,
                  'shutter_temperature_delta_bool': false,
                  'shutter_temperature_delta': 2,
                });`

Les requêtes sont aussi réalisées depuis l'arduino sous cette forme : 

`Firebase.Firestore.createDocument(&fbdo, FIREBASE_PROJECT_ID, "", documentPath.c_str(), content.raw())`

Où le Path ressemble à ça : `sensor_data/sensord_id_1/date_actuelle/heure_actuelle`




# Fonctionnement

L'application SmartShade fonctionne en orchestrant des échanges entre différents composants, notamment l'API Agromet pour les données météorologiques et Firestore pour la gestion des données utilisateur. Voici un aperçu du fonctionnement de ces échanges :

## 1. **Capteurs et Données Locales :**
   - Les capteurs d'humidité et de température installés dans la maison collectent des données environnementales.
   - Ces données locales sont utilisées pour prendre des décisions automatisées, telles que le contrôle des volets en fonction des conditions climatiques internes.

## 2. **API Agromet :**
   - L'application SmartShade utilise l'API Agromet pour récupérer des données météorologiques externes.
   - Des requêtes sont envoyées à l'API Agromet pour obtenir des informations telles que la température extérieure, les prévisions météorologiques, etc.

## 3. **Intégration des Données :**
   - Les données des capteurs locaux et celles de l'API Agromet sont intégrées pour obtenir une vision complète de l'environnement.
   - Par exemple, la décision de fermer les volets peut dépendre de la température intérieure ainsi que des prévisions météorologiques.

## 4. **Communication avec Firestore :**
   - Les données collectées, y compris les préférences utilisateur, les scénarios d'automatisation, et les événements détectés, sont stockées dans Firestore, la base de données de Firebase.
   - L'application communique régulièrement avec Firestore pour mettre à jour les informations et récupérer des paramètres personnalisés.

## 5. **Automatisation et Contrôle :**
   - En fonction des données intégrées, des scénarios prédéfinis et des préférences utilisateur, l'application prend des décisions automatisées sur le contrôle des volets.
   - L'utilisateur peut également contrôler manuellement les volets à distance via l'application.

## 6. **Feedback :**
   - Les retours utilisateur, comme les changements manuels, sont également enregistrés dans Firestore pour une amélioration continue.

## 7. **Sécurité et Authentification :**
   - Les échanges de données avec Firestore sont sécurisés grâce aux mécanismes d'authentification de Firebase.
   - Les informations sensibles, telles que les identifiants d'utilisateur et les données météorologiques, sont traitées de manière sécurisée.

En résumé, SmartShade tire parti des données locales, des informations météorologiques externes via l'API Agromet, et des capacités de stockage sécurisées de Firestore pour offrir une automatisation intelligente et une expérience utilisateur optimale.