# Technique

## Équipements

| Équipement | Quantité | Rôle dans l’expérience |
| --- | ---: | --- |
| Projecteurs | 3 | Projeter le PNJ au fond, le mini-jeu à gauche et le retour vidéo de la réalité virtuelle à droite. |
| Écran tactile, zone de réponse | 1 | Afficher les choix et recevoir les réponses ainsi que les commandes « Jouer » et « Rejouer ». |
| Écran tactile, zone de jeu | 1 | Recevoir les appuis et les glissements du mini-jeu. Le mur de gauche reprend l’image du jeu et montre l’indice révélé. |
| Casque RV et manettes compatibles | 1 ensemble | Explorer le décor 3D et saisir ou examiner les objets qui révèlent des indices. |
| Ordinateur | 1 | Exécuter le jeu principal, piloter les projections et les interfaces tactiles, gérer le chronomètre, enregistrer les réponses et calculer le score. |
| Haut-parleurs | 2 | Diffuser la voix de le PNJ, la musique et les sons de début, d’avertissement et de fin. Le casque diffuse les sons propres à la RV. |
| Routeur local et câbles | 1 ensemble | Relier le casque autonome et l’ordinateur au réseau local. Raccorder les trois projecteurs et les deux écrans à l’hôte. Prévoir les liaisons vidéo et tactiles nécessaires. |
| Mobilier, alimentation et signalétique | 1 ensemble | Installer les projecteurs et les écrans, fixer les câbles, délimiter la zone de RV et placer la pancarte d’accueil. |


## Logiciels

| Logiciel ou composant | Utilisation prévue |
| --- | --- |
| Figma | Maquetter l’accueil, les questions, le chronomètre, le mini-jeu et l’écran de résultat. |
| Unity et C# | Créer le décor et les objets interactifs en 3D, développer le questionnaire et le mini-jeu tactile, gérer le déroulement de la partie et piloter les projections, les animations et les sons. |
| OpenXR et XR Interaction Toolkit | Gérer le suivi du casque et des manettes ainsi que les interactions avec les objets dans la scène de RV. |
| Reaper | Monter et ajuster les enregistrements de voix et les effets sonores. |
| Communication sur le réseau local | Synchroniser la manche entre l’hôte et le casque de RV et transmettre le retour vidéo du casque. |

## Synoptique

| Étape | Déclenchement | Comportement technique |
| --- | --- | --- |
| Accueil | Mise en marche | Le mur du fond affiche le titre et le PNJ. Le bouton « Jouer » apparaît dans la zone de réponse. La musique d’ambiance commence. |
| Introduction | Appui sur « Jouer » | Le bouton disparaît. La date virtuelle présente la mission sur le mur du fond. Les haut-parleurs diffusent sa voix. |
| Début de la manche | Fin de l’introduction | L’hôte démarre le compte à rebours de 120 secondes, projette la première question et le chronomètre au fond, affiche les choix dans la zone de réponse et active les deux stations. |
| Recherche et réponses | Interaction avec un objet en RV, résolution de l’énigme ou choix d’une réponse | Le mini-jeu est projeté à gauche et le retour vidéo du casque à droite. Chaque station révèle ses indices au fil des interactions. Les joueurs se les communiquent oralement. L’hôte enregistre la réponse choisie et présente la question suivante. |
| Avertissement | 10 secondes restantes | Le chronomètre devient rouge et un signal sonore avertit les joueurs. |
| Résultat | Chronomètre à zéro | L’hôte verrouille les réponses, met les stations en attente, puis projette le pourcentage de compatibilité et la réaction du PNJ sur le mur du fond. |
| Nouvelle partie | Appui sur « Rejouer » | L’hôte efface les réponses, réinitialise les indices et le mini-jeu, puis ramène les stations à l’accueil. |


## Plans

Vue de dessus de l’installation;

<img width="1009" height="515" alt="planInstalation" src="https://github.com/user-attachments/assets/5af33b33-6e95-43e4-a3d0-1001be84a172" />


| Emplacement | Aménagement |
| --- | --- |
| Au fond | Le projecteur central affiche le PNJ, les questions, le chronomètre et le résultat. Un haut-parleur est placé de chaque côté du mur de projection. |
| Au centre, devant le PNJ | La zone de réponse accueille l’écran tactile sur lequel les joueurs choisissent leurs réponses. |
| À gauche | La zone de jeu accueille l’écran tactile du mini-jeu. Le projecteur de gauche reprend l’image du jeu sur le mur latéral. |
| À droite | La zone de RV est réservée au casque et à ses manettes. Le projecteur de droite affiche ce que voit la personne qui porte le casque. |


## Budget

| Poste | Quantité | Coût direct prévu en cas de prêt ou de réemploi |
| --- | ---: | ---: |
| Projecteurs | 3 | 0 $ CA si disponibles dans le studio |
| Ordinateur et deux écrans | 1 ensemble | 0 $ CA si disponibles |
| Casque RV et manettes | 1 ensemble | 0 $ CA si disponibles |
| Haut-parleurs, routeur, câbles, alimentation et mobilier | 1 ensemble | 0 $ CA si disponibles |
| Pancarte et délimitation au sol | 1 ensemble | 25 $ CA  |
| Adaptateurs ou câbles manquants | Au besoin | 50 $ CA  |
| Marge pour imprévus | 1 | 25 $ CA réservés |
| --- | ---: | ---: |
| **Total de l’enveloppe proposée** | | **100 $ CA** |

Cette planification suppose que le collège prête le matériel principal.
