+++
title = "Annexe E - React Native avec EAS build"
weight = 5
+++

Il est possible de faire les builds sur un serveur Expo. Pour ce faire, il suffit de s'inscrire et d'être très patient. C'est un service qui est gratuit. Par contre, avec un abonnement, il est possible d'exécuter les builds plus rapidement.

## Installation expo-dev-client

```bash
npx expo install expo-dev-client
```

## Installation eas-cli (pour les builds)

```bash
npm install -g eas-cli
```

## Tester le expo start dans le terminal

```bash
npx expo start
```

## Créer un compte sur expo.dev

https://expo.dev

## Login dans le terminal

```bash
eas login
```

## Initialiser le projet eas

```bash
eas init
```

## Pour iOS, enregistrer votre iPhone (ou autre device)

```bash
eas device:create
```

Suivre les instructions pour y ajouter votre profil.

Voir https://docs.expo.dev/tutorial/eas/ios-development-build-for-devices/#provisioning-profile

## Exécuter votre build iOS

```bash
eas build --platform ios --profile development
```

## Exécuter votre build pour Android

```bash
eas build --platform android --profile development
```

## Pour mettre votre téléphone en mode developer

https://docs.expo.dev/guides/ios-developer-mode/

## Référence

Documentation officielle Expo:
https://docs.expo.dev

Vidéo Youtube:
https://www.youtube.com/watch?v=TJVc2D3LaPk
