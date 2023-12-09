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
![Diagramme de flux](https://github.com/Hellisse/SmartShade/assets/92713802/fd49fb22-9e3e-45e2-9a60-dd4dd4486e8f)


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

Nous utilisons une API externe pour notre application, l'API d'Agromet qui nous permet de récupérer gratuitement les données météo de la station météorologique la plus proche des utilistaeurs.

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

`shutterDelta = jsonDocument["fields"]["shutter_temperature_delta_bool"]["booleanValue"];
      Serial.println(String(jsonDocument["fields"]["shutter_temperature_delta_bool"]["booleanValue"]));`





> 