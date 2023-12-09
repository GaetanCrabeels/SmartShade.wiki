## déploiement

Pour déployer l'application flutter sur un Android il faut réaliser ces étapes : 

1. Aller dans `android/app/build.gradle` et vérifier la configuration.
On peut changer la version du code ainsi que la version du nom en fonction des déploiements.

2. Ensuite il faut construire l'application avec la commande : `flutter build apk --release`

3. Upload l'apk de l'application sur l'Android store afin qu'elle soit accessible.


## Devops

Nous avons intégré plusieurs principes DevOps tout au long de ce projet, avec un accent particulier sur la collaboration, aussi bien au sein de notre équipe qu'avec notre client.

### Intégration Continue (CI) : 

En ce qui concerne l'intégration continue, nous avons adopté une approche utilisant différentes branches, notamment une branche dev qui assure un environnement commun pour le développement. Nous avons également mis en place un suivi des mises à jour du code afin de garantir que nous travaillons toujours sur la version la plus récente et fonctionnelle.
### Déploiement Continu (CD) : 

Pour ce qui est du déploiement continu, bien que la branche master soit dédiée à une version stable, elle n'est pas actuellement utilisée, car l'application n'a pas encore été déployée. Lorsque l'application sera déployée et nécessitera des mises à jour, la branche master sera réservée aux versions stables, et les mises à jour seront effectuées uniquement lorsque nous aurons une certitude quant à la stabilité de la nouvelle version.

Par ailleurs, l'utilisation de Git a été fondamentale dans notre approche, offrant un système de versioning pour notre code et la possibilité de revenir à des états antérieurs en cas de problèmes.

 ### Collaboration et Communication :


Dans le contexte de l'application SmartShade, la collaboration et la communication entre les membres de l'équipe sont optimisées grâce à l'utilisation synergique de GitHub Projects et Discord. GitHub Projects offre une plateforme de gestion des tâches intégrée, permettant à l'équipe de planifier, suivre et organiser les différentes phases du développement. Les fonctionnalités de tableau Kanban de GitHub Projects facilitent la visualisation des tâches, leur progression, et la répartition des responsabilités au sein de l'équipe. 

Parallèlement, Discord sert de plateforme de communication en temps réel, offrant des canaux dédiés pour les différentes équipes ou aspects du projet. Les fonctionnalités de chat vocal et écrit dans Discord permettent des échanges rapides et informels, favorisant ainsi la communication instantanée. Les réunions virtuelles sont simplifiées grâce aux canaux vocaux dédiés, permettant des discussions plus approfondies et des résolutions rapides de problèmes.