+++
title = "React Native avec Android (serveur CMV)"
weight = 2
+++

## 1. Aller chercher votre projet sur git

```bash
git clone adresse-git-code
```

## 2. Naviguez dans le répertoire du projet

```bash
cd manetteLab3
```

## 3. Mettre les variables d'environnement à jour (container de CMV)

```bash
export ANDROID_HOME="/usr/lib/android-sdk"
```

## 4.1 Ajout Debug keystore

Aller dans ./android/app

```bash
keytool -genkey -v -keystore debug.keystore -storepass android -alias androiddebugkey -keypass android -keyalg RSA -keysize 2048 -validity 10000
```

## 4.2 Mettre exécutable gradlew

N'oubliez pas de mettre gradlew sous .\android en exécutable via la commande chmod.

## 5. Exécutez les instructions pour que votre cellulaire Android soit en developer mode

https://www.samsung.com/uk/support/mobile-devices/how-do-i-turn-on-the-developer-options-menu-on-my-samsung-galaxy-device/

## 6. Debug USB / Debug Wifi

Branchez maintenant votre cellulaire Android et mettez-le en mode debug USB / Debug Wifi (à ON)

Notez bien l'adresse _ip_ et le _port_. Vous allez le réutiliser.

Sur le serveur distant, connectez-vous sur celui-ci avec la commande

```bash
adb pair 10.10.x.x:port
```

Acceptez les autorisations lorsque la fenêtre apparaît.

## 7. Valider la présence du téléphone

```bash
adb devices
```

## 8. Exécutez pour Android

```bash
npx expo run:android
```

Le build devrait commencer et l'application devrait s'installer sur le cellulaire. Vous verrez alors cet écran:

![Terminal affichant BUILD SUCCESSFUL, un code QR et le démarrage de Metro Bundler](expobuild.png)

## 9. Partir expo

Plus souvent qu'autrement, il faut repartir expo et démarrer l'application directement du téléphone.

Assurez-vous d'être en mode **development build**.

![Terminal indiquant Using development build](expobuild2.png)

```bash
npx expo start
```

## 10. Troubleshooting

### Ajout du keystore file debug.keystore

Si vous avez cette erreur lors de la commande : `npx expo run:android`

Recommencez 4.1

## Référence

https://docs.expo.dev/tutorial/create-your-first-app/
