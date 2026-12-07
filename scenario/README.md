# Scénario

Cette section présente le déroulement de l’expérience interactive.

<!-- Pour chaque scène, ajouter une image, un court texte descriptif et une explication de la transition. -->

<!--
Éléments du scénarimage

Séquence visuelle
Illustrer chaque scène pour montrer ce qui sera projeté ou affiché. Selon les besoins du projet, utiliser des captures d’écran, des croquis ou des rendus en 3D.

Points d’interaction
Montrer où et quand les joueurs interagissent avec l’installation et comment leurs actions influencent le déroulement ou les effets visuels et sonores.

Évolution du récit
Montrer comment l’expérience avance au fil des interactions et quels chemins elle peut prendre selon les choix des joueurs.

Retours visuels et sensoriels
Annoter ou illustrer les réponses visuelles, sonores ou tactiles aux actions des joueurs, comme les changements d’éclairage, les transitions vidéo ou les effets sonores.
-->

## Scène 1 — Accueil et présentation du PNJ

![](./cafe.jpg)

**Ce que l’interacteur voit**

- Le titre du jeu « L.A.R.P »
- Le personnage non-joueur (PNJ) sur l’écran principal
- Un bouton « Jouer » pour lancer l’expérience
- Les consignes du jeu
- Les deux stations interactives, celle de réalité virtuelle (RV) et celle du jeu tactile

**Ce que l’interacteur entend**

- Une musique d’ambiance
- La voix du PNJ, qui accueille les joueurs et leur explique leur mission
- Des effets sonores quand les joueurs appuient sur les boutons

### Tableau des automatisations

| Déclenchement                    | Effet visuel                                                     | Effet sonore                          | Effet interactif                                    |
| -------------------------------- | ---------------------------------------------------------------- | ------------------------------------- | --------------------------------------------------- |
| Mise en marche de l’installation | Le titre, le PNJ et le bouton « Jouer » apparaissent             | Musique d’ambiance                    | Le bouton « Jouer » devient accessible              |
| Appui sur « Jouer »              | Le bouton disparaît, le PNJ s’anime et les consignes s’affichent | Son de confirmation, puis voix du PNJ | Les joueurs découvrent leur mission                 |
| Fin de la présentation           | La première question et le chronomètre s’affichent               | Son de début de partie                | Les deux stations s’activent et la scène 2 commence |

### Tableau des actions

| Verbe d’action | Condition ou contexte                   | Effet visuel                          | Effet sonore        | Effet interactif          |
| -------------- | --------------------------------------- | ------------------------------------- | ------------------- | ------------------------- |
| Entrer         | Les joueurs entrent dans la salle       | Aucun                                 | Aucun               | Accès à l’installation    |
| Observer       | Les joueurs regardent l’écran principal | Aucun                                 | Aucun               | Découverte de l’interface |
| Appuyer        | Un joueur appuie sur « Jouer »          | Le bouton disparaît et le PNJ s’anime | Son de confirmation | La présentation commence  |

## Scène 2 — Recherche d’indices et questionnaire

![Scénarimage à venir](./scene2.png)

**Ce que l’interacteur voit**

- Le PNJ sur l’écran principal
- Les questions et les choix de réponses
- Un chronomètre qui indique le temps restant
- Un environnement en 3D à explorer en réalité virtuelle, avec des objets à examiner
- Un mini-jeu d’énigmes sur l’écran tactile
- Les indices qui apparaissent après certaines interactions

**Ce que l’interacteur entend**

- La voix du PNJ, qui pose les questions
- Une musique d’ambiance pendant la recherche
- Des effets sonores quand les joueurs manipulent des objets
- Des sons de confirmation quand un joueur découvre un indice ou résout une énigme
- Un signal sonore quand le temps est presque écoulé

### Tableau des automatisations

| Déclenchement                | Effet visuel                                      | Effet sonore                        | Effet interactif                                       |
| ---------------------------- | ------------------------------------------------- | ----------------------------------- | ------------------------------------------------------ |
| Début de la scène            | Le chronomètre affiche deux minutes               | Son de début de partie              | Le questionnaire et les deux stations s’activent       |
| Chaque seconde écoulée       | Le chronomètre se met à jour                      | Aucun                               | Le temps disponible diminue                            |
| Résolution de l’énigme       | Un indice apparaît                                | Son de réussite                     | Le joueur en apprend davantage sur le PNJ              |
| Enregistrement d’une réponse | La question suivante s’affiche, s’il en reste une | Son de transition, puis voix du PNJ | Les nouveaux choix de réponses deviennent accessibles  |
| Dix secondes restantes       | Le chronomètre devient rouge                      | Son d’avertissement                 | Aucun                                                  |
| Fin du compte à rebours      | Les questions disparaissent                       | Son de fin de partie                | Les interactions se désactivent et la scène 3 commence |

### Tableau des actions

| Verbe d’action | Condition ou contexte                                   | Effet visuel                                          | Effet sonore        | Effet interactif                                                          |
| -------------- | ------------------------------------------------------- | ----------------------------------------------------- | ------------------- | ------------------------------------------------------------------------- |
| Enfiler        | Un joueur enfile le casque de RV                        | Aucun                                                 | Aucun               | Accès à l’environnement en réalité virtuelle                              |
| Regarder       | Le joueur tourne la tête dans le casque                 | Le point de vue change                                | Aucun               | Le joueur observe son environnement                                       |
| Se déplacer    | Le joueur utilise les manettes                          | Le point de vue se déplace dans l’environnement en 3D | Son de déplacement  | Le joueur explore l’environnement                                         |
| Saisir         | Le joueur sélectionne un objet avec une manette         | L’objet se déplace                                    | Son de manipulation | Le joueur peut examiner l’objet                                           |
| Examiner       | Le joueur examine un objet qui contient un indice       | L’indice apparaît                                     | Son de découverte   | Le joueur en apprend davantage sur le PNJ                                 |
| Toucher        | Un joueur appuie sur un élément du mini-jeu tactile     | L’élément s’anime                                     | Son d’interaction   | L’élément est sélectionné                                                 |
| Faire glisser  | Le joueur déplace un élément sur l’écran tactile        | L’élément suit son doigt                              | Son de manipulation | Le joueur avance dans l’énigme                                            |
| Communiquer    | Les joueurs se parlent pour partager leurs découvertes  | Aucun                                                 | Voix des joueurs    | Les joueurs mettent leurs indices en commun                               |
| Choisir        | Un joueur sélectionne une réponse sur l’écran principal | La réponse choisie est mise en évidence               | Son de confirmation | La réponse est enregistrée et le résultat de compatibilité est mis à jour |

## Scène 3 — Résultat de compatibilité

![](./simulation%20date%20ver%203.png)

**Ce que l’interacteur voit**

- Le PNJ sur l’écran principal
- Une animation qui révèle le pourcentage de compatibilité
- La réaction du PNJ, qui varie selon le résultat
- Un bouton « Rejouer »

**Ce que l’interacteur entend**

- Une musique de fin
- Un effet sonore quand le résultat apparaît
- La voix du PNJ, qui réagit au résultat

### Tableau des automatisations

| Déclenchement             | Effet visuel                                  | Effet sonore             | Effet interactif                               |
| ------------------------- | --------------------------------------------- | ------------------------ | ---------------------------------------------- |
| Début de la scène         | L’écran passe à la présentation des résultats | Son de transition        | Le jeu calcule le pourcentage de compatibilité |
| Fin du calcul             | Une animation fait apparaître le pourcentage  | Son de révélation        | Les joueurs découvrent leur résultat           |
| Compatibilité élevée      | Le PNJ se montre enthousiaste                 | Réaction positive du PNJ | Aucun                                          |
| Compatibilité moyenne     | Le PNJ réagit avec réserve                    | Réaction mitigée du PNJ  | Aucun                                          |
| Compatibilité faible      | Le PNJ se montre déçu                         | Réaction négative du PNJ | Aucun                                          |
| Fin de la réaction du PNJ | Le bouton « Rejouer » apparaît                | Aucun                    | Les joueurs peuvent relancer l’expérience      |

### Tableau des actions

| Verbe d’action | Condition ou contexte               | Effet visuel                | Effet sonore        | Effet interactif                                           |
| -------------- | ----------------------------------- | --------------------------- | ------------------- | ---------------------------------------------------------- |
| Retirer        | Le joueur retire son casque de RV   | Aucun                       | Aucun               | Le joueur cesse d’utiliser la station de réalité virtuelle |
| Observer       | Les joueurs regardent leur résultat | Aucun                       | Aucun               | Les joueurs découvrent leur compatibilité avec le PNJ      |
| Appuyer        | Un joueur appuie sur « Rejouer »    | L’écran revient à l’accueil | Son de confirmation | Le jeu se réinitialise et revient à la scène 1             |
| Quitter        | Les joueurs quittent l’installation | Aucun                       | Aucun               | Fin de leur expérience                                     |
