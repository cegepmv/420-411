+++
title = "Annexe F - Simulateur Android"
weight = 6
+++

1. Rendez-vous dans Android Studio et cliquez sur le petit icône suivant:

   ![Icône du Device Manager dans Android Studio](androiddevicemanager.png)

2. Cliquez sur le + en haut. Prenez l'option _create virtual device_.

   ![Bouton + et option Create Virtual Device](ajoutdevice.png)

3. Choisissez un cellulaire dans la liste avec une version de API.

   ![Liste des cellulaires virtuels proposés](listeDevice.png)

4. Choisissez les options (version du API, etc.)

5. Validez que le cellulaire est dans la liste des devices.

   ![Cellulaire virtuel présent dans la liste des devices](validationdevice.png)

6. Maintenant, quand vous aurez à faire un test. Vous allez pouvoir sélectionner ce nouveau téléphone.

   ![Sélection du nouveau téléphone pour exécuter un test](executerAvecSimulateur.png)

## Connectez votre téléphone avec Wifi (simulateur)

Toujours à l'aide de Android Studio, dans **Device Manager**.

1. Cliquez sur le bouton Play de votre téléphone virtuel.

   ![Bouton Play du téléphone virtuel dans Device Manager](startSim.png)

   Le cellulaire devrait être dans votre écran après son démarrage.

   ![Téléphone virtuel démarré à l'écran](simExemple.png)

2. Ouvrez un terminal et entrez la commande :

   ```bash
   adb devices
   ```

   Vous devriez voir au moins un émulateur connecté.

   ![Résultat de adb devices avec un émulateur connecté](emulateurConnecte.png)

3. Rendre votre cell en mode debug.

   Faites une recherche pour build number et cliquez sur build number 7 fois.

   Ensuite, faites une recherche sur Wireless debug.

   Cliquez sur wireless debug en bas.

   ![Option Wireless debug dans les paramètres du téléphone](wirelessdebug.png)

   Acceptez les debug.

   ![Fenêtre pour accepter le debug](acceptDebug.png)

## Validez votre device (simulator)

```bash
adb devices
```

Votre device devrait être visible (device, non pas offline).

Si vous avez plusieurs devices. Repartez le serveur.

```bash
adb kill-server
adb start-server
```

4. Il est maintenant possible de déployer votre application sur votre émulateur s'il n'est pas offline.

5. Fermer le simulateur lorsque vous avez terminé les tests.

   ![Bouton pour fermer le simulateur](fermerSim.png)
