## Technologies

### Matériel nécessaire
* Une carte Arduino (ex. : Arduino Uno)
* Capteur de température et humidité (ex. : DHT11) : 
Le capteur DHT11 fournit des données brutes sous forme de valeurs numériques. Nous devrons utiliser les fonctions appropriées pour convertir ces valeurs en degrés Celsius pour la température et en pourcentage d'humidité relative.
* Capteur de luminosité (ex. : LDR) 
* Capteur de proximité (ex. : APDS9960)
* Fils de connexion et une breadboard
* Un ordinateur avec l'IDE Arduino installé 

### Support 

Nous avons décidé d'utiliser, pour notre projet, une carte Arduino car celle-ci était la mieux désignée pour la création de notre prototype. 
Notre autre choix était d'utiliser un Raspberry pi. Bien que les 2 supports nous permettent de réaliser notre prototype, ils ne font pas exactement la même chose. 

#### Carte Arduino : 

1. Il s'agit d'une carte électronique avec microcontrôleur, ce qui signifie qu'elle est principalement conçu pour le contrôle de périphériques électroniques. Il a des entrées/sorties numériques et analogiques pour se connecter à des capteurs, des actionneurs, etc.
2. La carte est simple à utiliser et permet de la prendre en main assez rapidement.
3. Elle est principalement utilisé pour des projets où la réactivité en temps réel est essentielle, comme la robotique, les capteurs et les actionneurs simples, les projets embarqués.
4. Moins chère qu'un Raspberry Pi.
5. Elle peut être connecté à des périphériques via des broches GPIO (entrées/sorties), mais la connectivité réseau est limitée.
6. Pas de stockage interne important (généralement pas de stockage persistant).

#### Raspberry pi :

1. C'est un ordinateur monocarte complet avec un processeur, de la RAM, des ports USB, HDMI, Ethernet, etc. Il peut fonctionner comme un ordinateur de bureau et exécuter un système d'exploitation complet comme Linux.
2. Son matériel et son système d'exploitation étants plus important, il peut être un peu plus compliqué à configurer et à utiliser, mais il offre une plus grande flexibilité.
3. Idéal pour des projets qui nécessitent une connectivité Internet, des interfaces graphiques, la diffusion multimédia, le serveur web, etc.
4. Plus flexible en termes de choix de langage.
5. Généralement plus coûteux qu'une carte Arduino.
6. Posséde une connectivité réseau intégrée (Ethernet ou Wi-Fi), ce qui en fait un choix plus adapté aux projets liés à Internet.
7. Stockage plus important car Utilise une carte microSD pour le stockage du système d'exploitation et des données.

### Logiciel nécessaire
* IDE Arduino (https://www.arduino.cc/en/software).



## Langage utilisé 

* C via l'IDE Arduino : 

c'est le langage compatible avec la carte, il est essentiel pour son contrôle du matériel, ses performances en temps réel, son vaste écosystème de bibliothèques, sa compatibilité matérielle étendue et sa simplicité, ce qui en fait un choix idéal pour les projets électroniques nécessitant un contrôle matériel direct et une réactivité immédiate.
* Le langage microPython avait été imaginé pour le contrôle mais il n'est pas compatible avec la carte Arduino sélectionnée.

### Firebase (NodeJs + DB)
**Facilité de mise en route** : En utilisant Firebase, nous bénéficierons d'une courbe d'apprentissage modérée, ce qui nous permettra de commencer notre projet plus rapidement. Les outils prêts à l'emploi de Firebase nous éviteront de devoir créer des solutions personnalisées dès le début, accélérant ainsi notre démarrage.

**Rapidité de développement** : Les services intégrés de Firebase, tels que l'authentification, la base de données en temps réel et l'hébergement web, nous permettront de développer plus rapidement les fonctionnalités essentielles de notre application. Cela sera particulièrement précieux lorsque nous chercherons à valider rapidement notre concept.

**Gestion des données en temps réel** : La base de données en temps réel de Firebase est un atout essentiel pour notre projet, car elle permet de stocker et de synchroniser rapidement les données liées aux capteurs de luminosité, de température et de qualité de l'air.

**Intégration avec Node.js** : Même si nous en sommes au début du projet, l'intégration de Firebase avec Node.js nous donnera la flexibilité nécessaire pour développer des fonctionnalités backend personnalisées au fur et à mesure de l'évolution de notre application.

**Évolutivité future** : Firebase est conçu pour évoluer avec notre projet. Nous pourrons commencer par utiliser ses fonctionnalités de base et explorer des fonctionnalités plus avancées à mesure que nos besoins spécifiques se développent.

**Soutien de la communauté des développeurs et documentation complète** : Firebase est appuyé par une communauté active de développeurs et propose une documentation complète. Cela nous aidera à résoudre les problèmes potentiels et à obtenir un soutien précieux tout au long du développement de notre projet.

### Flutter (Application mobile)
Framework opensource créé par Google qui se base sur le langage Dart. 

**Interface utilisateur riche et personnalisable** : Flutter offre une grande flexibilité dans la création d'interfaces utilisateur riches et personnalisées. Cela nous permet de concevoir des interfaces pour notre application de contrôle de volets qui répondent parfaitement à nos besoins spécifiques et offrent une expérience utilisateur fluide.

**Communauté active et support de Google** : Flutter bénéficie d'une communauté de développeurs active et du soutien de Google. Cela signifie que nous aurons accès à une documentation complète, à des exemples de code et à un support en cas de problèmes.

**Réutilisation de code** : La capacité de réutiliser le code sur plusieurs plateformes réduit les efforts de développement, ce qui est particulièrement utile pour notre projet, car nous ciblons à la fois iOS et Android.

**Écosystème en croissance** : L'écosystème Flutter ne cesse de s'agrandir, avec de nombreuses bibliothèques tierces et des plugins qui peuvent nous aider à intégrer des fonctionnalités spécifiques à notre projet.
