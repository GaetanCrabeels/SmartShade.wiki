# A. Schémas

##  Structure de l'application

## Schémas utiles : 

### Schéma physique et logique:
![Diagramme vierge](https://github.com/Hellisse/SmartShade/assets/92713802/42c6d60f-6b68-4a19-92c5-6b1bc6342b4e)
### Diagramme de flux :
![Diagramme de flux](https://github.com/Hellisse/SmartShade/assets/92713802/16f7fe03-6ce2-4e52-8f5c-120a0a83b965)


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








> 