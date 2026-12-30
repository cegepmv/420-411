+++
title = "Laboratoire 1"
weight = 1
+++

En équipe de 2 personnes, vous serez appelés à créer une manette qui contrôle des vidéos disponibles en ligne.

1. Créer un projet Figma avec un prototype.
2. Créer une manette pour contrôler un flux vidéo.
3. Faire l'intégration web (React) dans VSCode. Il est possible d'utiliser l'IA (votre GitHub Copilot avec le serveur MCP de Figma) pour créer la page à partir de votre maquette. Voir [Créer la page avec l'IA](#créer-la-page-avec-lia-optionnel).
4. Ajouter les librairies i18n pour gérer plusieurs langues dans l'interface web.
5. Ajouter une langue et changer la langue par défaut (2 langues au total minimum).
6. Ajouter le texte avec le standard i18n.

## Instructions pour le laboratoire

### Outils utilisés

- VSCode
- Figma
- npm
- GitHub
- GitHub Copilot et le serveur MCP de Figma (optionnel)

### Actions possibles

- Jouer
- Arrêter
- Suivant et précédent
- CC (sous-titres dans une autre langue)
- Connexion à la TV ou le terminal
- Changer volume
- Offrir de l'aide (bouton Aide ?)

### CSS

- https://www.w3schools.com/css/css3_buttons.asp
- https://www.w3schools.com/css/css_border.asp
- https://www.w3schools.com/css/default.asp

### HTML Validation

- https://developer.mozilla.org/en-US/docs/Web/HTML/Constraint_validation

## Créer la page avec l'IA (optionnel)

Le MCP (Model Context Protocol) permet à un assistant IA d'utiliser des outils externes. Avec le serveur MCP de Figma, GitHub Copilot peut lire votre maquette directement dans Figma (disposition, couleurs, textes) et s'en servir pour écrire vos composantes React.

### Prérequis

- Votre projet React est créé et ouvert dans VSCode.
- GitHub Copilot est activé avec votre compte étudiant. [Copilot Student](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/enable-copilot/set-up-for-students) est gratuit pour les étudiants vérifiés.
- Votre compte Figma a accès à la maquette. Utilisez un compte [Figma Éducation](https://www.figma.com/education/) : un compte gratuit (Starter) est limité à 20 appels par mois au serveur MCP.

### Ajouter le serveur MCP de Figma dans VSCode

1. Ouvrez la palette de commandes (Ctrl+Shift+P, ou Cmd+Shift+P sur Mac).

2. Choisissez **MCP: Open Workspace Folder Configuration**. Si le fichier `mcp.json` n'existe pas, VSCode vous propose de le créer.

3. Ajoutez cette configuration et sauvegardez le fichier :

   ```json
   {
     "inputs": [],
     "servers": {
       "figma": {
         "url": "https://mcp.figma.com/mcp",
         "type": "http"
       }
     }
   }
   ```

4. Cliquez sur **Start** au-dessus du nom du serveur, puis sur **Allow access** pour autoriser VSCode à accéder à votre compte Figma.

### Générer la page à partir de la maquette

1. Dans Figma, sélectionnez le frame de votre manette et copiez son lien (clic droit, **Copy/Paste as**, **Copy link to selection**).

2. Dans VSCode, ouvrez le chat de GitHub Copilot en mode agent et collez le lien dans votre demande. Par exemple :

   ```text
   À partir de ce frame Figma : <lien de votre frame>
   Crée une composante React Manette.jsx dans src/components.
   Respecte la disposition, les couleurs et les espacements de la maquette.
   Ajoute les boutons jouer, arrêter, suivant, précédent, volume, CC et aide.
   Utilise useState pour l'état de lecture et un fichier CSS séparé.
   N'ajoute aucune nouvelle librairie.
   ```

3. Comparez le résultat avec votre maquette, puis demandez des corrections précises, une à la fois.

4. Relisez le code généré et assurez-vous de le comprendre. Testez chaque état (power, play, pause, etc.) et faites un commit quand ça fonctionne.

5. Remplacez les textes écrits dans le code par des clés i18n (étapes 4 à 6).

{{% notice style="tip" title="Pour un meilleur résultat" %}}
Nommez vos calques, utilisez des composantes et l'Auto-Layout dans Figma. Travaillez un frame ou une composante à la fois plutôt que toute la maquette.
{{% /notice %}}

{{% notice style="warning" title="Déclaration obligatoire" %}}
Si vous utilisez l'IA, vous devez le déclarer dans votre fichier README.md : l'outil utilisé, les parties du code générées et vos prompts principaux.
{{% /notice %}}

### Documentation

- [Installer le serveur MCP de Figma](https://developers.figma.com/docs/figma-mcp-server/remote-server-installation/#vs-code)
- [Limites d'utilisation du serveur MCP de Figma](https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/)
- [Utiliser des serveurs MCP dans VSCode](https://code.visualstudio.com/docs/agent-customization/mcp-servers)

## Projet de référence

https://github.com/420-411-MV/demo-i18n

Voir les instructions dans le projet de référence.

### Référence

- [Annexe A - Configuration i18n dans React](/12-annexes/01-i18n-react/)

### Git

- https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet
- https://gist.github.com/brandon1024/14b5f9fcfd982658d01811ee3045ff1e

## Évaluation

10% du total de la session

| Critère | Pondération |
| --- | --- |
| Maquette(s) déposée(s) dans le répertoire du projet | 20% |
| Travail de préparation (documents, modèle conceptuel) | 10% |
| Travail en équipe | 30% |
| Qualité du code, respect des différents états (power, play, pause, etc.) | 40% |

- Les fichiers doivent être dans GitHub.
- La maquette doit être dans Figma. (Sinon max 60% des points)
- Partagez le lien **Figma** vers mon courriel.

## Fichier README.md

- Mettre les étapes d'installations (npm install, etc.)
- Mettre le modèle conceptuel.
- Mettre la description des rôles de chaque membre de votre équipe (qui a fait quoi).
- Vos références (sources de votre code copié / réutilisé).
- Votre utilisation de l'IA, s'il y a lieu (obligatoire) : l'outil, les parties du code générées et les prompts principaux.

{{% notice style="warning" title="Remise" %}}
Remise le **21 février 2025** - minuit.

10% de retard à partir du 22 février.
{{% /notice %}}
