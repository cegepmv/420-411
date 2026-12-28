+++
title = "React Native avec iOS (macOS)"
weight = 3
+++

# Installer brew

    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

Source: https://brew.sh/

# Installer nodejs

    brew install node

Exécutez les commandes pour mettre NODE dans votre path. Le code devrait être affiché après l'installation.

# Installer java

    brew install openjdk@17

Exécutez les commandes pour mettre JDK dans votre path. Le code devrait être affiché après l'installation.

# Installer XCode avec option iOS 18+

Aller dans l'App Store et installer XCode.

# Ajoutez la clef ssh à vos paramètres github

Source: https://docs.github.com/fr/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account

    ssh-keygen -t ed25519 -C "your_email@example.com"

Puis copiez le contenu du fichier ~/.ssh/clef.pub dans une nouvelle clef

Aller sur github.com et connectez-vous.

github->Settings->SSH and GPG keys->New SSH key

# Mettre iPhone en developer mode

https://codeparrot.ai/blogs/what-is-developer-mode-on-iphone-how-to-enable-it

# Ajoutez un certificat sur votre cellulaire

Connectez-vous sur developer.apple.com

Allez dans votre profile et choisissez Certificats, Identifiants et profils.

Ajoutez un device (Register a new device)

Donnez lui un nom pour identifier le cellulaire.

Entrez la valeur du UUID.

Source: https://developer.apple.com/help/account/devices/register-a-single-device/#:~:text=In%20Certificates%2C%20Identifiers%20%26%20Profiles%2C,Unique%20Device%20Identifier%20(UDID).

## Pour trouver le UUID

Va dans XCode
Dans le menu clique sur Window-> Devices and simulator
Dans l'onglet Devices, sélectionne ton iphone
Sélectionnes le champ Identifier-> UUID.
Clique droit pour copier sa valeur. Ajoute ce téléphone sur developper.apple.com

N'oublie pas d'aller dans XCode - Window - Device and simulator (vérifie si tu vois ton téléphone et qu'il est accessible et en mode developper).

Mets ton cellulaire en mode debug à ON (menu sécurité et confidentialité) et reboot!

# Valider la présence de votre téléphone (via Debug USB)

    xcrun xctrace list devices

Votre téléphone devrait être dans la liste == Devices == (en haut).

# Créez le projet react native avec expo (si vous partez de zéro)

    npx create-expo-app@latest manetteLab3 --template blank

Vous pouvez aussi faire un clone de votre projet.

    git clone urlprojetici

# Navigué dans le répertoire du projet

    cd manetteLab3

# Créez un dossier ios

    npx expo prebuild -p ios

# Exécutez le code avec un cellulaire iPhone

    npx expo run:ios --device

# Créer un profile avec le nom de l'application et le device (iPhone)

https://developer.apple.com/fr/help/account/provisioning-profiles/create-a-development-provisioning-profile/

et ensuite appliquez le profile dans xcode

https://help.apple.com/xcode/mac/current/#/deva899b4fe5

# Setup avec Chromecast

Voir la documentation en ligne:
https://react-native-google-cast.github.io

# Ajouter les droits locales à votre application pour l'accès Wifi

Il est possible dans le cas de l'utilisation de l'application avec Chromecast de devoir ajouter un accès au réseau local.

# Pour choisir une différente version de l'app Xcode via cette commande (optionel)

    sudo xcode-select --switch /Applications/Xcode_15.0.app
