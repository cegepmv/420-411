+++
title = "React Native avec iOS (macOS)"
weight = 3
+++

## Installer brew

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Source: https://brew.sh/

## Installer nodejs

```bash
brew install node
```

Exécutez les commandes pour mettre NODE dans votre path. Le code devrait être affiché après l'installation.

## Installer java

```bash
brew install openjdk@17
```

Exécutez les commandes pour mettre JDK dans votre path. Le code devrait être affiché après l'installation.

## Installer Xcode avec option iOS 18+

Aller dans l'App Store et installer Xcode.

## Ajoutez la clef ssh à vos paramètres GitHub

Source: https://docs.github.com/fr/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

Puis copiez le contenu du fichier ~/.ssh/clef.pub dans une nouvelle clef

Aller sur github.com et connectez-vous.

GitHub -> Settings -> SSH and GPG keys -> New SSH key

## Mettre iPhone en developer mode

https://codeparrot.ai/blogs/what-is-developer-mode-on-iphone-how-to-enable-it

## Ajoutez un certificat sur votre cellulaire

1. Connectez-vous sur developer.apple.com
2. Allez dans votre profil et choisissez Certificats, Identifiants et profils.
3. Ajoutez un device (Register a new device)
4. Donnez-lui un nom pour identifier le cellulaire.
5. Entrez la valeur du UDID.

Source: https://developer.apple.com/help/account/devices/register-a-single-device/#:~:text=In%20Certificates%2C%20Identifiers%20%26%20Profiles%2C,Unique%20Device%20Identifier%20(UDID).

### Pour trouver le UDID

1. Va dans Xcode
2. Dans le menu clique sur Window -> Devices and simulator
3. Dans l'onglet Devices, sélectionne ton iPhone
4. Sélectionne le champ Identifier -> UDID.
5. Clique droit pour copier sa valeur. Ajoute ce téléphone sur developer.apple.com

N'oublie pas d'aller dans Xcode - Window - Device and simulator (vérifie si tu vois ton téléphone et qu'il est accessible et en mode developer).

Mets ton cellulaire en mode debug à ON (menu sécurité et confidentialité) et reboot!

## Valider la présence de votre téléphone (via Debug USB)

```bash
xcrun xctrace list devices
```

Votre téléphone devrait être dans la liste == Devices == (en haut).

## Créez le projet React Native avec expo (si vous partez de zéro)

```bash
npx create-expo-app@latest manetteLab3 --template blank
```

Vous pouvez aussi faire un clone de votre projet.

```bash
git clone urlprojetici
```

## Naviguez dans le répertoire du projet

```bash
cd manetteLab3
```

## Créez un dossier ios

```bash
npx expo prebuild -p ios
```

## Exécutez le code avec un cellulaire iPhone

```bash
npx expo run:ios --device
```

## Créer un profil avec le nom de l'application et le device (iPhone)

https://developer.apple.com/fr/help/account/provisioning-profiles/create-a-development-provisioning-profile/

et ensuite appliquez le profil dans Xcode

https://help.apple.com/xcode/mac/current/#/deva899b4fe5

## Setup avec Chromecast

Voir la documentation en ligne:
https://react-native-google-cast.github.io

## Ajouter les droits locaux à votre application pour l'accès Wifi

Il est possible dans le cas de l'utilisation de l'application avec Chromecast de devoir ajouter un accès au réseau local.

## Pour choisir une différente version de l'app Xcode via cette commande (optionnel)

```bash
sudo xcode-select --switch /Applications/Xcode_15.0.app
```
