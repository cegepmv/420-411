+++
title = "Annexe A - Configuration i18n dans React"
weight = 1
+++

A - Création de configuration i18n dans React

## Création du projet

```bash
npm create vite@latest mon-i18n -- --template react
cd mon-i18n
npm install
npm run dev
```

## Validation de la création du projet

Connectez-vous à l'adresse indiquée ( http://localhost:5173/ ) puis assurez-vous que tout fonctionne.

## Ajout de la librairie react-i18next

```bash
npm install react-i18next i18next --save
```

Il faut aussi ajouter la librairie pour détecter la langue (important si vous récupérez le i18n.js).

```bash
npm install i18next-http-backend i18next-browser-languagedetector --save
```

### Création du fichier de configuration i18n.js

Utilisez le fichier i18n.js à créer dans les instructions de la page de référence [ci-bas](https://react.i18next.com/latest/using-with-hooks).

```js
import i18n from 'i18next';
import Backend from 'i18next-http-backend';
import LanguageDetector from 'i18next-browser-languagedetector';
import { initReactI18next } from 'react-i18next';
import translationEn from "/public/locales/en/translation.json"
import translationFr from "/public/locales/fr/translation.json"

const resources = {
  en: {
    translation: translationEn,
  },
  fr: {
    translation: translationFr,
  }
};

i18n
  // load translation using http -> see /public/locales
  // learn more: https://github.com/i18next/i18next-http-backend
  .use(Backend)
  // detect user language
  // learn more: https://github.com/i18next/i18next-browser-languageDetector
  .use(LanguageDetector)
  // pass the i18n instance to react-i18next.
  .use(initReactI18next)
  // init i18next
  // for all options read: https://www.i18next.com/overview/configuration-options
  .init({
    resources,
    fallbackLng: 'en',
    debug: true,
  });

export default i18n;
```

### Ajout de la librairie i18n dans votre App.jsx

```js
import './i18n';
```

## Création d'une composante avec i18n

1. Faites un petit nettoyage dans App.jsx

2. Créez un répertoire **components**

3. Créez une composante **Header.jsx** dans le répertoire **components**.

4. Ajoutez votre Header dans le App.jsx pour voir son texte.

5. Dans votre composante, utilisez ce hook pour utiliser les traductions.

   ```js
   import { useTranslation } from 'react-i18next';
   ...
   const { t, i18n } = useTranslation();
   ```

6. Utilisez la fonction **t** pour traduire un texte.

   ```js
   t('votre-choix')
   ```

7. Créez le fichier de traduction dans /public/locales/fr/translation.json

   ```json
   {
     "votre-choix": "Votre choix"
   }
   ```

   {{% notice style="warning" title="Fichier anglais requis" %}}
   Le fichier i18n.js importe aussi /public/locales/en/translation.json. Créez-le de la même façon, sinon l'import échoue.
   {{% /notice %}}

8. Testez votre page et ajoutez les autres textes dans chaque langue au besoin.

## Changer la langue par défaut

Il est possible tout dépendant de votre application, de changer la langue par défaut.

```js
i18n.changeLanguage('en-US');
```

Tentez de créer un bouton pour changer la langue de votre choix.

**Indice**: Utilisez le concept des hooks en React pour rendre l'expérience dynamique.

## Référence

https://react.i18next.com/latest/using-with-hooks
