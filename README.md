# Bibliothèque FSM — application installable (PWA)

Coquille légère hébergée sur GitHub Pages : elle ouvre l'application Apps Script « Bibliothèque des fiches de sécurité machine »
en plein écran et permet de l'installer comme une icône (téléphone, tablette ou ordinateur).

- Sur ordinateur : la bibliothèque s'ouvre directement (Chrome et Edge proposent aussi l'installation via l'icône de la barre d'adresse).
- Sur téléphone ou tablette : une page explique comment l'installer, avec un lien pour l'ouvrir sans installer.
- Lien direct vers une fiche : `https://lmno-prevention.github.io/bibliotheque-fsm/?m=MAC-3`.

## Mise en ligne
1. Ouvrez `config.js` et collez l'adresse /exec de l'application (Apps Script > Déployer > Gérer les déploiements).
2. Settings > Pages > Source : « Deploy from a branch », branche `main`, dossier `/ (root)`.
3. Adresse obtenue : https://lmno-prevention.github.io/bibliotheque-fsm/

## Côté Apps Script
- `doGet` autorise déjà l'affichage dans un cadre (`XFrameOptionsMode.ALLOWALL`).
- Après toute modification du code : Déployer > Gérer les déploiements > nouvelle version (l'adresse /exec ne change pas).
- Accès du déploiement : avec « Dans le domaine », la connexion Google ne peut pas s'afficher dans un cadre ; le lien « Ouvrir directement » prend alors le relais.

## Mise à jour de la coquille
Changer `VERSION` dans `sw.js` (v1 -> v2) après avoir modifié index.html, config.js ou les icônes.
