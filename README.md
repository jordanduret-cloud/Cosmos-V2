# COSMOS

L'univers en 3D et en zoom continu, dans le navigateur : système solaire en temps réel, étoiles proches et exoplanètes, nébuleuses, trous noirs, pulsars, Voie lactée et galaxies.

## Mise en ligne

Le dépôt se publie tel quel avec GitHub Pages : *Settings → Pages → Deploy from a branch → `main` / root*. Il n'y a aucune étape de compilation. Une fois ouverte, l'application peut être installée et fonctionne hors ligne.

Après une modification, changer `VERSION` dans `sw.js` pour que les appareils déjà installés reçoivent la mise à jour.

## Contenu

- **Lune** : position calculée avec les principaux termes de la théorie lunaire de Meeus, précise à la minute d'arc ; les 20 éclipses du catalogue NASA 2027-2030 retombent à 2 minutes près.
- **Système solaire** : Soleil, 8 planètes, Pluton, 28 lunes, ceinture principale, troyens, ceinture de Kuiper et nuage d'Oort (hypothétique). Positions calculées à la date affichée (éléments képlériens JPL).
- **Engins** : ISS, Hubble, James Webb, Voyager 1 et 2, New Horizons, en maquettes simplifiées.
- **Étoiles** : 41 000 étoiles réelles jusqu'à la magnitude 8, et 32 étoiles où se rendre, de Proxima à R136a1. Alpha du Centaure A-B et Sirius A-B tournent sur leurs orbites réelles ; TRAPPIST-1 et ses 7 planètes, Proxima b et d.
- **Nébuleuses et amas** : 18 images d'observatoire placées à leur distance et à leur taille réelles, dont 5 du télescope James Webb (Piliers de la Création en version Hubble ou Webb, Falaises cosmiques, Anneau austral, WR 124, NGC 346).
- **Extrêmes** : trous noirs avec déviation de la lumière calculée rayon par rayon, pulsars, magnétar, quasar.
- **Galaxies** : modèle 3D de la Voie lactée, Andromède en photo depuis la Terre et en 3D sous les autres angles, et 11 autres galaxies en images, jusqu'à la Roue de chariot à 500 millions d'années-lumière.
- Recherche par nom, fiches détaillées, contrôle du temps, cinq visites guidées.
- **Agenda** : éclipses de Soleil et de Lune jusqu'en 2030 (catalogue NASA), étoiles filantes des 12 prochains mois avec la phase de la Lune, oppositions des planètes. Pour chaque éclipse, le pourcentage, les heures et la visibilité depuis une ville au choix (ou la position de l'appareil) sont calculés, et « Voir dans COSMOS » montre l'éclipse dans la simulation.

## Fichiers

- `index.html` : toute l'application (interface, moteur, shaders, données).
- `stars.json` : catalogue d'étoiles compacté (5 valeurs par étoile : direction x, y, z, magnitude × 100, indice B−V × 1000).
- `earth-*.jpg/png` : textures de la Terre. `img-*.jpg` : nébuleuses et galaxies.
- `manifest.json`, `sw.js`, `icon-*.png` : installation et fonctionnement hors ligne.

## Limites connues

- Les sondes lointaines suivent une trajectoire rectiligne approchée, valable autour de la date actuelle ; la position de l'ISS et de Hubble sur leur orbite est indicative.
- Les lunes autres que la Lune ont la bonne orbite et la bonne période, mais une position indicative le long de l'orbite.
- Les nébuleuses et galaxies lointaines sont des images plates qui font face à la caméra.
- La surface des exoplanètes est imaginée. La forme des bras de la Voie lactée est un modèle.
- Le ciel derrière un trou noir n'est pas déformé ; les trous noirs sont traités sans rotation.

## Crédits

- Three.js r128.
- Textures de la Terre : NASA Blue Marble / Earth Observatory, via le paquet `three-globe`.
- Catalogue d'étoiles : paquet `d3-celestial`.
- Piliers de la Création, nébuleuse du Crabe, nébuleuse de l'Anneau, galaxie du Sombrero : NASA, ESA, Hubble (STScI).
- Images du télescope James Webb (Piliers, Falaises cosmiques, Anneau austral, WR 124, NGC 346, Quintette de Stephan, Roue de chariot) : données NASA, ESA, CSA, traitement Yuval Harpaz (dépôt `yuval-harpaz/astro`, licence GPL-3.0).
- Orbites d'Alpha du Centaure A-B : Pourbaix et Boffin (2016) ; Sirius A-B : Bond et al. (2017).
- Autres images du catalogue Messier : reprises du dépôt `Odiend1/messier-api`. Leur origine exacte reste à vérifier avant toute diffusion large ; les crédits affichés dans l'application pour ces images sont indicatifs.
