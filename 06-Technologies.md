## Technologies

### Matériel nécessaire

- **Une carte Arduino (ex. : Arduino Uno)**
- **Capteur de température et humidité (ex. : DHT11) :** Le capteur DHT11 fournit des données brutes sous forme de valeurs numériques. Nous devrons utiliser les fonctions appropriées pour convertir ces valeurs en degrés Celsius pour la température et en pourcentage d'humidité relative.
- **Capteur de luminosité (ex. : LDR)**
- **Capteur de proximité (ex. : APDS9960)**
- **Fils de connexion et une breadboard**
- **Un ordinateur avec l'IDE Arduino installé**

### Support

Nous avons opté pour une carte Arduino pour notre projet car elle était la mieux adaptée à la création de notre prototype. Notre autre option était d'utiliser un Raspberry Pi. Bien que les deux supports nous permettent de réaliser notre prototype, ils ont des fonctionnalités distinctes.

#### Carte Arduino : 

1. Carte électronique avec microcontrôleur, conçue principalement pour le contrôle de périphériques électroniques.
2. Simple à utiliser et rapide à prendre en main.
3. Idéale pour des projets nécessitant une réactivité en temps réel.
4. Moins coûteuse qu'un Raspberry Pi.
5. Connectivité limitée et pas de stockage persistant important.

#### Raspberry Pi :

1. Ordinateur monocarte complet capable de fonctionner comme un ordinateur de bureau.
2. Plus complexe à configurer mais offre une plus grande flexibilité.
3. Adapté à des projets nécessitant une connectivité Internet et des fonctionnalités plus complexes.
4. Plus coûteux mais plus flexible en termes de langages de programmation.
5. Connectivité réseau intégrée et stockage sur carte microSD.

### Logiciel nécessaire

- **IDE Arduino :** [Lien vers le téléchargement](https://www.arduino.cc/en/software).

## Langage utilisé 

### C via l'IDE Arduino 

Le langage C est compatible avec la carte Arduino et est idéal pour le contrôle du matériel, offrant de bonnes performances en temps réel et un vaste écosystème de bibliothèques. Le langage microPython, bien qu'initialement envisagé, n'est pas compatible avec la carte Arduino sélectionnée.

### Firebase (NodeJs + DB)

Firebase est choisi pour sa facilité de mise en route, sa rapidité de développement, et sa gestion des données en temps réel. L'intégration avec Node.js offre la flexibilité nécessaire pour le développement backend, et Firebase est conçu pour évoluer avec le projet. La communauté active de développeurs et la documentation complète de Firebase sont des atouts supplémentaires.

### Flutter (Application mobile)

Flutter, un framework open source créé par Google basé sur le langage Dart, est choisi pour sa capacité à créer des interfaces utilisateur riches et personnalisables, sa communauté active et le support de Google, la réutilisation de code sur plusieurs plateformes, et son écosystème en croissance.
