# Cours Interface humain-machine

Ce dépôt contient le site du cours, généré avec [Hugo](https://gohugo.io/) et le thème Relearn, inclus comme sous-module Git.

## Prérequis

- [Git](https://git-scm.com/)
- [Hugo Extended](https://gohugo.io/installation/) (version 0.165.0 ou plus récente)

## Récupérer le projet

Pour cloner le dépôt avec le thème :

```bash
git clone --recurse-submodules https://github.com/cegepmv/420-411.git
cd 420-411
```

Si le dépôt est déjà cloné sans ses sous-modules, exécutez plutôt :

```bash
git submodule update --init --recursive
```

## Démarrer le site localement

À la racine du dépôt, lancez le serveur Hugo :

```bash
hugo server --renderToMemory
```

Ouvrez l'adresse indiquée dans le terminal. Comme le site est configuré sous le chemin `/420-411/`, l'adresse locale ressemble généralement à :

```text
http://localhost:1313/420-411/
```

Hugo met à jour la prévisualisation automatiquement lorsque vous modifiez le contenu ou les fichiers du site. L'option `--renderToMemory` garde les fichiers générés en mémoire et évite de modifier le dossier `public/`, qui est suivi par Git.

Pour arrêter le serveur, utilisez `Ctrl+C` dans le terminal.
