# FCA Extract

Application Windows qui produit des extractions Excel à partir de FCA Manager, et contrôle les saisies (dates, états, doublons).

Ce dépôt sert uniquement à diffuser l'application. Le code source n'y est pas.

## Télécharger

La dernière version est sur la page [Releases](https://github.com/caine777-data/fca-extract-releases/releases/latest) : prenez le fichier `FCAExtract-Setup-<version>.exe`.

## Installer

Double-cliquez sur le fichier téléchargé. L'application n'est pas signée par un certificat payant : si Windows affiche « Windows a protégé votre ordinateur », cliquez sur *Informations complémentaires*, puis sur *Exécuter quand même*.

## Mises à jour

Au démarrage, FCA Extract vérifie si une nouvelle version existe et vous propose de l'installer.

## Contenu du dépôt

- `version.json` : numéro de la dernière version, lu par l'application au démarrage.
- `etat.json` : état du service, lu par l'application au démarrage.
