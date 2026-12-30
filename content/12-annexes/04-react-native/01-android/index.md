+++
title = "React Native avec Android"
weight = 1
+++

## 1. Créer votre projet avec le nom de votre choix

```bash
npx create-expo-app@latest manetteLab3 --template blank
```

### 1a. Ou récupérer votre projet à partir de GitHub

```bash
git clone adresseDeVotreProjet
```

## 2. Naviguez dans le répertoire du projet

```bash
cd manetteLab3
```

## 3. Mettre les variables d'environnement à jour

![Champ Android SDK Location dans les paramètres d'Android Studio (Languages & Frameworks, Android SDK)](androidHome.png)

Pour Windows, valider le chemin de votre installation du SDK dans Android Studio.

Vous avez le choix de mettre la variable d'environnement à toutes les fois dans votre console.

```bat
set ANDROID_HOME=C:/Android/SDK
```

Sinon, vous pouvez mettre ça dans vos variables d'environnement de façon permanente. Voici la documentation comment le faire.

https://www.malekal.com/comment-modifier-la-variable-path-sous-windows-10-11/

Ensuite, vous devez mettre dans le PATH, le chemin de la commande **adb**.

Pour ceux qui ne se souviennent pas à quoi sert le PATH, vous devez faire un peu de rattrapage et visiter ce site:

https://fr.wikipedia.org/wiki/Chemin_d%27acc%C3%A8s#:~:text=Sur%20Linux%20(et%20Unix)%2C,juste%20leur%20nom%20de%20base.

## 4. Créer les répertoires natifs

```bash
npx expo prebuild --platform android
```

Les répertoires ios et android devraient être créés.

### 4.1 Ajout Debug keystore

Aller dans ./android/app

```bash
keytool -genkey -v -keystore debug.keystore -storepass android -alias androiddebugkey -keypass android -keyalg RSA -keysize 2048 -validity 10000
```

### 4.2 Mettre exécutable gradlew (Machine Linux seulement)

N'oubliez pas de mettre gradlew sous .\android en exécutable via la commande **chmod**.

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

```text
Erreur: Task :app:validateSigningDebug FAILED
```

## Référence

https://docs.expo.dev/tutorial/create-your-first-app/
