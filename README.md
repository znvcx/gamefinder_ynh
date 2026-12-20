# GameFinder pour YunoHost

[GameFinder](https://github.com/znvcx/gamefinder) : choisis les jeux et les univers que tu aimes, une IA (ta propre clé) te propose des jeux réels qui te ressemblent, d'après RAWG, avec leur meilleur prix sur PC d'après CheapShark.

Ce dépôt contient le paquet YunoHost de GameFinder. Il n'est pas (encore) dans le catalogue officiel : on l'installe par son adresse.

## Installation

Depuis l'administration web : **Applications → Installer**, tout en bas, « Installer une application personnalisée », puis colle l'adresse de ce dépôt :

```
https://github.com/znvcx/gamefinder_ynh
```

Ou en ligne de commande :

```bash
sudo yunohost app install https://github.com/znvcx/gamefinder_ynh
```

À la fin, YunoHost affiche un **code d'installation** : saisis-le en créant ton compte pour devenir administrateur. Colle ensuite ta clé RAWG et ajoute un moteur IA dans la page Administration de l'application.

YunoHost 12.1.17 ou plus récent est nécessaire.

## Mises à jour

```bash
sudo yunohost app upgrade gamefinder -u https://github.com/znvcx/gamefinder_ynh
```

## Fonctionnement du paquet

- Node.js 22 est installé à part pour l'application, sans toucher au Node.js du système.
- GameFinder écoute uniquement en local ; nginx le relaie sur le domaine et le chemin choisis, sans mise en tampon pour la recherche en direct.
- La base SQLite est dans `/home/yunohost.app/gamefinder` et fait partie des sauvegardes YunoHost.
- Le secret de chiffrement des clés API et le code d'installation sont générés à l'installation et conservés dans les réglages de l'application.

## Licence

MIT, comme GameFinder.
