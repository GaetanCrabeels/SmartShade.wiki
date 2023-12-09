## Déploiement de l'Application Flutter SmartShade sur Android

Pour déployer l'application Flutter SmartShade sur Android, suivez ces étapes détaillées :

1. **Configurer le fichier `build.gradle` :**
   - Accédez au fichier `android/app/build.gradle`.
   - Vérifiez la configuration, notamment la version du code (`versionCode`) et la version du nom (`versionName`). Ces valeurs peuvent être ajustées en fonction des besoins de déploiement.

2. **Construire l'Application Flutter :**
   - Utilisez la commande suivante pour construire l'application en mode de publication (release) :
     ```
     flutter build apk --release
     ```
   - Cette commande générera un fichier APK optimisé pour la distribution.

3. **Générer la Clé de Signature (Optionnel) :**
   - Si vous n'avez pas encore généré de clé de signature pour signer l'APK, vous pouvez le faire à l'aide d'outils comme `keytool`.
   - La clé de signature est nécessaire pour publier l'application sur le Google Play Store.

4. **Signer l'APK (Optionnel) :**
   - Si une clé de signature a été générée à l'étape précédente, utilisez-la pour signer l'APK. Sinon, l'APK sera signé avec la clé par défaut de Flutter.

5. **Uploader l'APK sur le Google Play Store :**
   - Accédez à la [Console des développeurs Google Play](https://play.google.com/apps/publish/).
   - Créez une nouvelle application et suivez le processus d'ajout des détails de l'application.
   - Dans la section "Versions de production", ajoutez la version de l'APK construit précédemment.

6. **Publier l'Application :**
   - Après avoir ajouté l'APK à la version de production, vous pouvez la publier pour qu'elle soit disponible sur le Google Play Store.

En suivant ces étapes, vous pourrez déployer l'application Flutter SmartShade sur Android de manière structurée et conforme aux pratiques de déploiement d'applications Android. N'oubliez pas de consulter la documentation officielle de Flutter pour des informations supplémentaires sur le déploiement sur différentes plates-formes.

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