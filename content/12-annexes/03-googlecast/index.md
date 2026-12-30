+++
title = "Annexe C - Support Google Cast"
weight = 3
+++

## Introduction aux concepts

Le SDK Cast permet à un utilisateur de sélectionner du contenu audiovisuel en streaming à l'aide d'un émetteur, puis de le lire (ou de le caster sur) un autre appareil appelé récepteur, tout en contrôlant la lecture à l'aide de l'émetteur.

Le terme Expéditeur fait référence à une application qui joue le rôle de contrôleur pour la session Cast. Un expéditeur initie la session de diffusion et gère l'interaction de l'utilisateur avec le contenu.

Source:
https://developers.google.com/cast/docs/overview

## Web Sender

La documentation de Google Cast SDK permet de configurer des émetteurs ou des récepteurs. Dans notre cas, c'est un sender ou émetteur que l'on veut configurer.
Voici la documentation pour le web sender (à ne pas confondre avec le receiver):
https://developers.google.com/cast/docs/reference/web_sender

## Comment connecter à Chromecast avec Google Chrome

Utilisez l'option dans le menu en haut à droite pour choisir l'option **Cast**.

![Option Cast dans le menu de Google Chrome](cast.webp)

Ensuite, choisissez votre Chromecast dans la liste. Il y a plusieurs identifiants.

## 1. Ajout librairie Javascript dans index.html

Dans le fichier index.html, ajoutez **après** le module main.jsx, la ligne suivante:

```html
<script type="text/javascript" src="https://www.gstatic.com/cv/js/sender/v1/cast_sender.js?loadCastFramework=1"></script>
```

Cette librairie vous donnera accès à la configuration et les classes de référence
du SDK de Chromecast:
https://developers.google.com/cast/docs/reference

Laissez la documentation en anglais pour avoir les vrais noms de fonction.

## 2. Création component dédiée à Chromecast

### 2.1 Créer ensuite des hooks pour sauvegarder la session de Chromecast

Session: `chrome.cast.Session`

https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.Session

Exemple de hook pour la session :

```js
const [currentSession, setCurrentSession] = useState(null);
```

### 2.2 Session du média (créée après la session)

`chrome.cast.media.Media`

https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.media.Media

Ces 2 classes sont importantes pour créer une session et partir un média.

## 3. Initialiser la session

### 3.1 Vous devez créer une SessionRequest

```js
const sessionRequest = new chrome.cast.SessionRequest(chrome.cast.media.DEFAULT_MEDIA_RECEIVER_APP_ID);
```

Le paramètre appId doit être la valeur par défaut du receiver: `chrome.cast.media.DEFAULT_MEDIA_RECEIVER_APP_ID`

Voir https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.SessionRequest

### 3.2 Ensuite initialiser l'objet ApiConfig pour préparer l'appel initialize

```js
const apiConfig = new chrome.cast.ApiConfig(sessionRequest, sessionListener, receiverListener);
```

Voir https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.ApiConfig

### 3.3 Finalement, faites l'appel initialize

```js
chrome.cast.initialize(apiConfig, onInitSuccess, onError);
```

Ce bout de code doit être dans une fonction et appelé par un événement comme un onClick d'un bouton HTML.

Référence: https://developers.google.com/cast/docs/reference/web_sender/chrome.cast#.initialize

Vous serez en mesure d'automatiser cette partie une fois que votre code fonctionnera. En d'autres mots, vous n'aurez plus à cliquer pour démarrer votre session.

### 3.4 N'oubliez pas de créer les méthodes callback sessionListener, receiverListener, onInitSuccess et onError

Par exemple pour le sessionListener:

```js
const sessionListener = (newSession) => {
  console.log("CurrentSession received");
  setCurrentSession(newSession);
};
```

Pour les autres, je vous suggère de lire la documentation et de suivre les spécifications:

https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.ApiConfig

### 3.5 Tester la création de la session

Avant de charger le média, assurez-vous que la session est bel et bien créée. Ajoutez-y un console.log pour valider celle-ci.

## 4. Charger le média (avec la session)

La prochaine étape est de charger un média avec la session. Voici les étapes pour y
arriver.

### 4.1 Créer une instance de MediaInfo

Créer une instance avec la liste de vidéos fournie dans le cours.

Liste de vidéos:

```js
const videoList = [
  'https://transfertco.ca/video/DBillPrelude.mp4',
  'https://transfertco.ca/video/DBillSpotted.mp4',
  'https://transfertco.ca/video/usa23_7_02.mp4',
];
```

Création de l'instance:

```js
const mediaInfo = new chrome.cast.media.MediaInfo(videoList[currentVideoIndex], defaultContentType);
```

Il vous faut initialiser la valeur de l'index currentVideoIndex et la valeur du defaultContentType ('video/mp4').

https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.media.MediaInfo

### 4.2 Requête pour charger le mediaInfo

Créez maintenant la requête de ce mediaInfo pour le charger dans la session.

```js
const request = new chrome.cast.media.LoadRequest(mediaInfo);
```

https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.media.LoadRequest

### 4.3 LoadMedia

Utilisez la fonction loadMedia de votre session pour charger le média.

```js
currentSession.loadMedia(request, mediaSession => {
  console.log('Media chargé avec succès');
  initializeMediaSession(mediaSession);
}, onError);
```

L'objet **mediaSession** dans la méthode callback doit être sauvegardé via un hook pour réutiliser celle-ci.

## 5. Utilisez l'objet mediaSession pour contrôler le flux vidéo

Maintenant que vous avez reçu l'objet mediaSession, vous pouvez effectuer plusieurs opérations sur le ou les vidéos dans votre liste.

### 5.1 Pause

https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.media.Media#pause

### 5.2 Play (après le pause)

https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.media.Media#play

### 5.3 Seek (déplacement dans le temps du vidéo)

https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.media.Media#seek

### 5.4 Volume (de la session ou du média)

Du média:

https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.media.Media#setVolume

De la session (préférable):

https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.Session#setReceiverVolumeLevel

Exemple:

```js
const handleChangeVolume = (event, newVolume) => {
  if (currentSession) {
    currentSession.setReceiverVolumeLevel(newVolume, onMediaCommandSuccess, onError);
  }
};
```

### 5.5 Mute

https://developers.google.com/cast/docs/reference/web_sender/chrome.cast.Session#setReceiverMuted

## 6. Alternative aux autres méthodes énumérées ci-haut (version automatisée)

Pour automatiser la création de session avec le chargement du média. Il faut utiliser useEffect de React.

Dans un useEffect, il faut initialiser la session en utilisant un context :

https://developers.google.com/cast/docs/reference/web_sender/cast.framework.CastContext

Par exemple:

```js
window.cast.framework.CastContext.getInstance().setOptions({
  receiverApplicationId: window.chrome.cast.media.DEFAULT_MEDIA_RECEIVER_APP_ID,
  autoJoinPolicy: window.chrome.cast.AutoJoinPolicy.ORIGIN_SCOPED
});

const context = window.cast.framework.CastContext.getInstance();
```

{{% notice style="warning" title="Attendre le chargement de la librairie" %}}
La librairie Cast se charge de façon asynchrone: `cast.framework` n'existe pas tant qu'elle n'a pas appelé `window.__onGCastApiAvailable`. Selon la documentation de Google, ce gestionnaire doit être défini avant le chargement de la librairie, et l'initialisation se fait à l'intérieur:

```js
window['__onGCastApiAvailable'] = function(isAvailable) {
  if (isAvailable) {
    initializeCastApi();
  }
};
```

https://developers.google.com/cast/docs/web_sender/integrate#initialization
{{% /notice %}}

Il est important de garder le context pour y associer un **Listener**. Voir addEventListener :

https://developers.google.com/cast/docs/reference/web_sender/cast.framework.CastContext#addEventListener

Une fois que la session est créée, vous aurez un événement **window.cast.framework.SessionState.SESSION_STARTED**. Avec cet événement, vous
pouvez récupérer la session du context:

https://developers.google.com/cast/docs/reference/web_sender/cast.framework.CastContext#getCurrentSession

```js
context.getCurrentSession()
```

Tel que mentionné en 4.3, vous pourrez dès que vous avez la session, charger un média (loadMedia).

{{% notice style="warning" title="CastSession n'est pas chrome.cast.Session" %}}
`context.getCurrentSession()` retourne un `cast.framework.CastSession`. Ses méthodes n'ont pas la même signature que celles des sections 4 et 5: `loadMedia(request)` retourne une promesse (pas de callbacks), l'objet média s'obtient avec `getMediaSession()` et le volume se règle avec `setVolume()` et `setMute()`.

```js
const castSession = context.getCurrentSession();

castSession.loadMedia(request).then(() => {
  console.log('Media chargé avec succès');
  initializeMediaSession(castSession.getMediaSession());
}, onError);
```

https://developers.google.com/cast/docs/reference/web_sender/cast.framework.CastSession
{{% /notice %}}

### 6.1 Utilisation du bouton Chromecast

Si vous utilisez le context. Il est possible d'utiliser le bouton déjà conçu pour afficher l'état du Chromecast.

```jsx
<google-cast-launcher style={{ width: 40, height: 40 }}></google-cast-launcher>
```

### 6.2 Comment utiliser l'objet context ?

Vous devez remplacer le SessionRequest et le ApiConfig par ce bout de code dans votre fonction d'initialisation :

```js
const context = cast.framework.CastContext.getInstance();
context.setOptions({
  receiverApplicationId: appId,
  autoJoinPolicy: chrome.cast.AutoJoinPolicy.ORIGIN_SCOPED,
});
```

### 6.3 RemotePlayerController

Il est également possible de contrôler le media avec une interface RemotePlayerController et RemotePlayer:

https://developers.google.com/cast/docs/reference/web_sender/cast.framework.RemotePlayerController

### 6.4 Ajout d'un listener au context

Vous pouvez écouter via un listener certains événements. Tel que l'événement de changement d'état de la session.

```js
context.addEventListener(
  cast.framework.CastContextEventType.SESSION_STATE_CHANGED,
  (event) => {
    // event.sessionState: SESSION_STARTED, SESSION_ENDED, etc.
  }
);
```

### 6.5 Ajout d'un listener pour le RemotePlayerController

Vous pouvez avec cet objet créer un listener:

```js
remotePlayerController.addEventListener(
  window.cast.framework.RemotePlayerEventType.IS_PAUSED_CHANGED,
  function(event) {
    console.log('État de pause changé : ' + event.value);
  }
);
```
