# Configuration Firebase du projet

Pour des raisons de sécurités, les fichiers de configuration de Firebase ne sont pas disponibles publiquement (attention à ne pas push ces identifiants), vous devez faire votre propre projet pour tester l'application.

Créez un projet Firebase https://console.firebase.google.com.

Pour plus d'information suivre `Étape 1 : créer un projet Firebase` qui est identique sur n'importe quelle plateforme sur https://firebase.google.com/docs/android/setup#create-firebase-project.

## Android

Créez une application Android sur votre projet Firebase avec nom de package `fr.helpmeapp.oci`, normalement le projet est déjà configuré pour fonctionner sans autres modifications.

Vous devez ensuite récupérer le fichier `google-services.json` dans les paramètres et le placer dans le dossier `android\app`.

## Web App

Créez une application Web App sur votre projet Firebase.

Récupérez ensuite les identifiants dans les paramètres en copiant la variable `firebaseConfig` et en collant ces informations dans le fichier `web\index.html` à la place de `// firebaseConfig`.