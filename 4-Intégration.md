## Intégration

Dans le cadre de ce projet nous allons travailler avec un [Arduino](https://www.arduino.cc/) qui traite des données récupérées via des modules de capteurs externes.

### Matériel nécessaire
* Une carte Arduino (ex. : Arduino Uno)
* Capteur de température et humidité (ex. : DHT11) : 
Le capteur DHT11 fournit des données brutes sous forme de valeurs numériques. Nous devrons utiliser les fonctions appropriées pour convertir ces valeurs en degrés Celsius pour la température et en pourcentage d'humidité relative.
* Capteur de luminosité (ex. : LDR) 
* Capteur de proximité (ex. : APDS9960)
* Fils de connexion et une breadboard
* Un ordinateur avec l'IDE Arduino installé 

### Logiciel nécessaire
* IDE Arduino (https://www.arduino.cc/en/software).


### Traitement de signaux 

Le traitement de signaux est un élément essentiel pour convertir les émises par nos capteurs. Avec ces données nous allons réaliser les 

* Conversion des données brutes : 
Lorsque nous collectons des données à partir de capteurs, elles sont généralement sous forme de valeurs brutes qui nécessitent une conversion pour être comprises et interprétées correctement. Voici quelques exemples de conversion pour nos capteurs spécifiques :

1. Capteur de Température et Humidité (ex. : DHT11) : Le capteur DHT11 fournit des données brutes sous forme de valeurs numériques. Nous devrons utiliser les fonctions appropriées pour convertir ces valeurs en degrés Celsius pour la température et en pourcentage d'humidité relative.
2. Capteur de Luminosité (ex. : LDR) : Les capteurs LDR fournissent des valeurs analogiques qui doivent être converties en unités de mesure telles que les lux pour quantifier la luminosité ambiante.

* Filtrage des données : 
Le filtrage des données est essentiel pour éliminer le bruit et les fluctuations indésirables des données brutes.
* Analyse des données


