+++
title = "Annexe E - React Native avec EAS build"
weight = 5
+++

Il est possible de faire les builds sur un serveur Expo. Pour se faire, il suffit de s'inscrire et d'être très patient. C'est service qui est gratuit. Par contre, avec un abonnement, il est possible d'éxécuter les builds plus rapidement.

# Installation expo-dev-client

    npx expo install expo-dev-client

# Installation eas-cli (pour les builds)

    npm install -g eas-cli

# Tester le expo start dans le terminal

    npx expo start

# Créer un compte sur expo.dev

https://expo.dev

# Login dans le terminal

    eas login

# Initialiser le projet eas

    eas init

# Pour iOS, enregistrer votre iPhone (ou autre device)

    eas device:create

Suivre les instructions pour y ajouter votre profile.

Voir https://docs.expo.dev/tutorial/eas/ios-development-build-for-devices/#provisioning-profile

# Exécuter votre build iOS

    eas build --platform ios --profile development

# Exécuter votre build pour Android

    eas build --platform android --profile development

# Pour mettre votre téléphone en mode developper

https://docs.expo.dev/guides/ios-developer-mode/

# Référence

Documentation officiel Expo:
https://docs.expo.dev

Vidéo Youtube:
https://www.youtube.com/watch?v=TJVc2D3LaPk
