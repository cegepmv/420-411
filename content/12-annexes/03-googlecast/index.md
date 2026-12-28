+++
title = "Annexe C - Support Google Cast"
weight = 3
+++

# Instructions pour installer Chromecast (émetteur)

# Introduction aux concepts

Le SDK Cast permet à un utilisateur de sélectionner du contenu audiovisuel en streaming à l'aide d'un émetteur, puis de le lire (ou de le caster sur) un autre appareil appelé récepteur, tout en contrôlant la lecture à l'aide de l'émetteur.

Le terme Expéditeur fait référence à une application qui joue le rôle de contrôleur pour la session Cast. Un expéditeur initie la session de diffusion et gère l'interaction de l'utilisateur avec le contenu.

Source:
https://developers.google.com/cast/docs/overview

# Web Sender

La documentation de Google Cast SDK permet de configurer des émetteurs ou des récepteurs. Dans notre cas, c'est un sender ou émétteur que l'on veut configurer.
Voici la documentation pour le web sender (à ne pas confondre avec le receiver):
https://developers.google.com/cast/docs/reference/web_sender

# Comment connecter à chromecast avec Google Chrome

Utilisez l'option dans le menu en haut à droite pour choisir l'option **Cast**.

![](cast.webp)

Ensuite, choisissez votre chromecast dans la liste. Il y a plusieurs identifiants.

# 1. Ajout librairie Javascript dans index.html

Dans le fichier index.html, ajoutez **après** le module main.jsx, la ligne suivante:

     <script type="text/javascript" src="https://www.gstatic.com/cv/js/sender/v1/cast_sender.js?loadCastFramework=1"></script>

Cette librairie vous donnera accès à la configuration et les classes de référence
du SDK de Chromecast:
https://developers.google.com/cast/docs/reference
Laissez la documentation en anglais pour avoir les vrais noms de fonction.

# 2. Création component dédiée à Chromecast

## 2.1 Créer ensuite des hooks pour sauvegarder la session de Chromecast:

Session:
cast.framework.CastSession
https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.Session

Exemple de hook pour la session :

        const [session, setSession] = useState(null);

## 2.2 Session du média (créée après la session):

     chrome.cast.media.Media
     https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.media.Media

Ces 2 classes sont importantes pour créer une session et partir un média.

# 3. Initialiser la session

## 3.1 Vous devez créer une SessionRequest

    const sessionRequest = new chrome.cast.SessionRequest(chrome.cast.media.DEFAULT_MEDIA_RECEIVER_APP_ID);

Le paramèetre appId doit être la valeur par défaut du receiver: chrome.cast.media.DEFAULT_MEDIA_RECEIVER_APP_ID

Voir https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.SessionRequest

## 3.2 Ensuite initialiser l'objet ApiConfig pour préparer l'appel initialize.

    const apiConfig = new chrome.cast.ApiConfig(sessionRequest, sessionListener, receiverListener);

Voir https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.ApiConfig

## 3.3 Finalement, faitez l'appel initialize.

    chrome.cast.initialize(apiConfig, onInitSuccess, onError);

Ce bout de code doit être dans une fonction et appelez par un événement comme un onClick d'un bouton HTML.

Référence: https://developers.google.com/cast/docs/reference/web_sender/chrome.cast#.initialize

Vous serez en mesure d'automatiser cette partie une fois que votre code fonctionnera. En d'autres mots, vous n'aurez plus à cliquez pour démarrer votre session.

## 3.4 N'oubliez pas de créer les méthodes callback sessionListener, receiverListener, onInitSuccess et onErreur.

Par exemple pour le sessionListener:

     const sessionListener = (newSession) => {
    		console.log("CurrentSession received");
    		setCurrentSession(newSession);
    };

Pour les autres, je vous suggère de lire la documentation et de suivre les spécifications:

https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.ApiConfig

## 3.5 Tester la création de la session

Avant de charger le média, assurez-vous que la session est belle et bien créée. Ajoutez-y un console.log pour valider celle-ci.

# 4 Charger le média (avec la session)

La prochaine étape est de charger un média avec la session. Voici les étapes pour y
arriver.

## 4.1 Créer une instance de MediaInfo

Créer une instance avec la liste de vidéo fournit dans le cours.

Liste de vidéo:

    const videoList = [
    	'https://transfertco.ca/video/DBillPrelude.mp4',
    	'https://transfertco.ca/video/DBillSpotted.mp4',
    	'https://transfertco.ca/video/usa23_7_02.mp4',
    ];

Création de l'instance:

    const mediaInfo = new chrome.cast.media.MediaInfo(videoList[currentVideoIndex], defaultContentType);

Il vous faut initialiser la valeur de l'index currentVideoIndex et la valeur du defaultContentType ('video/mp4').

https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.media.MediaInfo

## 4.2 Requête pour charger le mediaInfo

Créez maintenant la requête de ce mediaInfo pour le charger dans la session.

    const request = new chrome.cast.media.LoadRequest(mediaInfo);

https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.media.LoadRequest

## 4.3 LoadMedia

Utilisez la function loadMedia de votre session pour charger le média.

    currentSession.loadMedia(request, mediaSession => {
                console.log('Media chargé avec succès (Promise)');
                initializeMediaSession(mediaSession);
            }, onError);

L'objet **mediaSession** dans la méthode callback doit être sauvegarder via un hook pour réutiliser celle-ci.

# 5 Utilisez l'objet mediaSession pour contrôler le flux vidéo.

Maintenant que vous avez reçu l'objet mediaSession, vous pouvez effectuer plusieurs opérations sur le ou les vidéos dans votre liste.

## 5.1 Pause

https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.media.Media#pause

## 5.2 Play (après le pause)

https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.media.Media#play

## 5.3 Seek (déplacement dans le temps du vidéo)

https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.media.Media#seek

## 5.4 Volume (de la session ou du média)

Du média:

https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.media.Media#setVolume

De la session (préférable):
https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.Session#setReceiverVolumeLevel

Exemple:
const handleChangeVolume = (event, newVolume) => {
if (currentSession) {
currentSession.setReceiverVolumeLevel(newVolume, onMediaCommandSuccess, onError);
}
}

## 5.5 Mute

https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.Session#setReceiverMuted

# 6 Alternative aux autres méthodes énumérées ci-haut (version automatisée)

Pour automatiser la création de session avec le chargement du média. Il faut utiliser useEffect de React.

Dans un useEffect, il faut initialiser la session en utilisant un context :

https://developers.google.com/cast/docs/reference/web_sender/cast.framework.CastContext

Par exemple:

      window.cast.framework.CastContext.getInstance().setOptions({
        receiverApplicationId: window.chrome.cast.media.DEFAULT_MEDIA_RECEIVER_APP_ID,
        autoJoinPolicy: window.chrome.cast.AutoJoinPolicy.ORIGIN_SCOPED
      });

      const context = window.cast.framework.CastContext.getInstance();

Il est important de garder le context pour y associer un **Listener**. Voir addEventListener :

https://developers.google.com/cast/docs/reference/web_sender/cast.framework.CastContext#addEventListener

Une fois que la session est créée, vous aurez un événement **window.cast.framework.SessionState.SESSION_STARTED**. Avec cet événement, vous
pouvez récupérer la session du context:

https://developers.google.com/cast/docs/reference/web_sender/cast.framework.CastContext#getCurrentSession

    context.getCurrentSession()

Tel que mentionné en 4.1, vous pourrez dès que vous avez la session, charger un média (loadMedia).

## 6.1 Utilisation du bouton chromecast

Si vous utilisez le context. Il est possible d'utiliser le bouton déjà conçu pour afficher l'état du chromecast.

      <google-cast-launcher style={{ width: 40, height: 40 }}></google-cast-launcher>

## 6.2 Comment utiliser l'objet context ?

Vous devez remplacer le SessionRequest et le ApiConfig par ce bout de code dans votre function d'initialisation :

    const context = cast.framework.CastContext.getInstance();
    context.setOptions({
      receiverApplicationId: appId,
      autoJoinPolicy: chrome.cast.AutoJoinPolicy.ORIGIN_SCOPED,
    });

## 6.3 RemotePlayerController

Il est également possible de contrôler le media avec un interface RemotePlayerControler et RemotePlayer:

https://developers.google.com/cast/docs/reference/web_sender/cast.framework.RemotePlayerController

## 6.4 Ajout d'un listener au context

Vous pouvez écouter via un listener certain événements. Tel que l'événement de changement d'état de la session.

     context.addEventListener(
      cast.framework.CastContextEventType.SESSION_STATE_CHANGED,
      (event) => {
        ...

## 6.5 Ajout d'un listener pour le RemotePlayerController

Vous pouvez avec cet objet créer un listener:

     remotePlayerController.addEventListener(
      window.cast.framework.RemotePlayerEventType.IS_PAUSED_CHANGED,
      function(event) {
        console.log('État de pause changé : ' + event.value);
      }
    );
