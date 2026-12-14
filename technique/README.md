# Technique

## Équipements

| Équipement | Quantité | Rôle dans l’expérience |
| --- | ---: | --- |
| Projecteurs Epson PowerLite 990U | 2 | Projeter le PNJ au fond, le mini-jeu à gauche et le retour vidéo de la réalité virtuelle à droite. |
| Écran tactile, zone de réponse | 1 | Afficher les choix et recevoir les réponses ainsi que les commandes « Jouer » et « Rejouer ». |
| Casque de RV et manettes compatibles | 1 ensemble | Explorer le décor 3D et saisir ou examiner les objets qui révèlent des indices. |
| Ordinateur | 1 | Exécuter le jeu principal, piloter les projections et les interfaces tactiles, gérer le chronomètre, enregistrer les réponses et calculer le score. |
| Interface audio USB | 1 si nécessaire | Envoyer la voix du PNJ, la musique et les effets sonores aux deux haut-parleurs. |
| Haut-parleurs | 2 | Diffuser la voix du PNJ, la musique et les sons de début, d’avertissement et de fin. Le casque diffuse les sons propres à la RV. |
| Routeur local et câbles | 1 ensemble | Relier le casque autonome et l’ordinateur au réseau local. Raccorder les trois projecteurs et les deux écrans à l’hôte. Prévoir les liaisons vidéo et tactiles nécessaires. |
| Mobilier, alimentation et signalétique | 1 ensemble | Installer les projecteurs et les écrans, fixer les câbles, délimiter la zone de RV et placer la pancarte d’accueil. |


### Choix des modèles et impact sur l’installation

| Équipement | Modèle ou capacité proposée | Impact sur l’expérience |
| --- | --- | --- |
| Carte graphique | NVIDIA GeForce RTX 2070 du studio, elle dispose de **8 Go de mémoire vidéo**. | L’ordinateur affiche le PNJ, anime le mini-jeu et reçoit le retour vidéo du casque. Avec un casque autonome, le rendu de la scène en RV se fait dans le casque. La fluidité doit être vérifiée avec le projet Unity pendant une partie complète. |
| Projecteurs | **3 Epson PowerLite 990U**, 3LCD, résolution native de 1 920 × 1 200 (16:10) et 3 800 lumens en mode normal. | Le format 16:10 sert de référence pour cadrer le PNJ, les questions et le mini-jeu. La luminosité et la lisibilité restent à vérifier sur chacun des trois murs avec l’éclairage du studio. |

## Logiciels

| Logiciel ou composant | Utilisation prévue |
| --- | --- |
| Figma | Maquetter l’accueil, les questions, le chronomètre, le mini-jeu et l’écran de résultat. |
| Unity et C# | Créer le décor et les objets interactifs en 3D, développer le questionnaire et le mini-jeu tactile, gérer le déroulement de la partie et piloter les projections, les animations et les sons. |
| Sketch Up | Modéliser le décor 3D de l’environnement de réalité virtuelle avant de l’intégrer dans Unity. |
| OpenXR et XR Interaction Toolkit | Gérer le suivi du casque et des manettes ainsi que les interactions avec les objets dans la scène de RV. |
| Reaper | Monter et ajuster les enregistrements de voix et les effets sonores. |
| Communication sur le réseau local | Synchroniser la manche entre l’hôte et le casque de RV et transmettre le retour vidéo du casque. |

## Synoptique

| Étape | Déclenchement | Comportement technique |
| --- | --- | --- |
| Accueil | Mise en marche | Le mur du fond affiche le titre et le PNJ. Le bouton « Jouer » apparaît dans la zone de réponse. La musique d’ambiance commence. |
| Introduction | Appui sur « Jouer » | Le bouton disparaît. Le PNJ présente la mission sur le mur du fond. Les haut-parleurs diffusent sa voix. |
| Début de la manche | Fin de l’introduction | L’hôte démarre le compte à rebours de 120 secondes, projette la première question et le chronomètre au fond, affiche les choix dans la zone de réponse et active les deux stations. |
| Recherche et réponses | Interaction avec un objet en RV ou choix d’une réponse | Le retour vidéo du casque eset projeté à droite. Chaque station révèle ses indices au fil des interactions. Les joueurs se les communiquent oralement. L’hôte enregistre la réponse choisie et présente la question suivante. |
| Avertissement | 10 secondes restantes | Le chronomètre devient rouge et un signal sonore avertit les joueurs. |
| Résultat | Chronomètre à zéro | L’hôte verrouille les réponses, met les stations en attente, puis projette le pourcentage de compatibilité et la réaction du PNJ sur le mur du fond. |
| Nouvelle partie | Appui sur « Rejouer » | L’hôte efface les réponses, réinitialise les indices et le mini-jeu, puis ramène les stations à l’accueil. |


## Plans

Vue de dessus de l’installation.

![Plan de l’installation](https://github.com/user-attachments/assets/653f0c06-d9f4-4177-bfb9-0aceb6092c4d)

| Emplacement | Aménagement |
| --- | --- |
| Au fond | Le projecteur central affiche le PNJ, les questions, le chronomètre et le résultat. Un haut-parleur est placé de chaque côté du mur de projection. |
| Au centre, devant le PNJ | La zone de réponse accueille l’écran tactile sur lequel les joueurs choisissent leurs réponses. |
| À gauche | La zone de jeu accueille l’écran tactile du mini-jeu. Le projecteur de gauche reprend l’image du jeu sur le mur latéral. |
| À droite | La zone de RV est réservée au casque et à ses manettes. Le projecteur de droite affiche ce que voit la personne qui porte le casque. |

<img width="1073" height="639" alt="Capture d’écran, le 2026-12-14 à 09 21 03" src="https://github.com/user-attachments/assets/55aa8a2e-240d-4bfa-bb80-e48fcb9e12c0" />


## Budget

| Poste | Quantité | Coût direct prévu en cas de prêt ou de réemploi |
| --- | ---: | ---: |
| Projecteurs Epson PowerLite 990U | 2 | 0 $ CA si disponibles dans le studio |
| Ordinateur avec carte graphique et deux écrans | 1 ensemble | 0 $ CA si disponibles |
| Casque de RV et manettes | 1 ensemble | 0 $ CA si disponibles |
| Haut-parleurs, routeur, câbles, alimentation et mobilier | 1 ensemble | 0 $ CA si disponibles |
| Pancarte et délimitation au sol | 1 ensemble | 25 $ CA  |
| Interface audio USB, si nécessaire | 1 | 0 $ CA si prêtée |
| Adaptateurs, répartiteur HDMI ou câbles manquants | Au besoin | 50 $ CA  |
| Marge pour imprévus | 1 | 25 $ CA réservés |
| --- | ---: | ---: |
| **Total de l’enveloppe proposée** | | **100 $ CA** |

Cette planification suppose que le collège prête le matériel principal. Les projecteurs Epson sont ceux du studio. Le modèle exact de la carte graphique et la disponibilité de l’interface audio restent à confirmer. Si un appareil doit être acheté ou loué, ajouter son coût au budget.
