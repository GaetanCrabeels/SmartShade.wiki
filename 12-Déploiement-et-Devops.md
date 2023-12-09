## déploiement

Pour déployer l'application flutter sur un Android il faut réaliser ces étapes : 

1. Aller dans `android/app/build.gradle` et vérifier la configuration.
On peut changer la version du code ainsi que la version du nom en fonction des déploiements.

2. Ensuite il faut construire l'application avec la commande : `flutter build apk --release`

3. Upload l'apk de l'application sur l'Android store afin qu'elle soit accessible.


## Devops

Nous avons appliqué plusieurs principes DevOps durant ce projet. Le principe que nous avons le plus mis en pratique est bien sur la collaboration entre nous et avec le client.

Pour l'intégration continue nous avons travaillé avec différentes branches ainsi qu'une branche `dev` nous permettant d'avoir un environnement commun. De plus nous avons fait un suivi des mise a jour du code afin de toujours essayer de travailler sur la dernière version fonctionnelle du code.

Pour le déploiement continu nous avons la branch `master` qui nous sert a avoir une version stable mais l'application n'étant pas encore déployée, elle n'est pas utilisée. Une fois l'application déployée et si celle-ci doit avoir des mises a jour, cette branche sera la branche mise à jour seulement quand on est sûr d'avoir une version stable.

Nous avons aussi travaillé avec Git, nous permettant d'avoir un versioning de notre code et revenir en arrière en cas de soucis.