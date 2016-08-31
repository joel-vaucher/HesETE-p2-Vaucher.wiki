# Cahier des charges

## Introduction

Jeu de plateforme 2D (une autre version du p2 du 1er semestre), avec le langage JAVA (à noter que le p2 du premier semestre était réalisé en Qt). La bibliothèque LibGDX va nous accompagner dans la réalisation de ce projet.  
Dans la lignée des jeux du même type, il s'agira d'un personnage parcourant une plateforme semée d'embuches, le but étant d'éviter les différents pièges et aller le plus loin possible. A la différence de la version du 1er semestres, les déplacements se feront par clics de la souris, non plus par les touches directionnelles du clavier. Le personnage pourra franchir certains obstacles grace à une option de téléportation qui sera implémentée en priorité. Une autre option du personnage qui viendras en fin de projet sera le changement de gravité en appuyant sur la barre espace.

## Objectif

### Version 1

Utilisation de tiled pour le stockage et la création de la map.  
Le personnage à une vitesse du chute MRUA. La map à une vitesse de défilement MRU.  
Un clic de souris déplace le joueur.

### Version 2 : amélioration

Les clics de souris ont un délai de récupération.  
Ajout du changement de gravité du joueur sur la barre espace.
Les vitesses du joueur et de la map sont différentes.  
Ajout d'un écran de menu et affichage du score.

### Version 3 : finition

Le personnage attend l'écran s'il est trop loin.  
Les plateformes et la map ont des vitesses différentes.

### Version 4 : amélioration possible

Le terrain contient des bonus.  
Le joueur possède un déplacement avec les flèches du clavier.

## Maquettes

### Interface de jeu

![Interface de jeu](https://github.com/joel-vaucher/HesETE-p2-Vaucher/blob/master/maquettes/maquette_gameplay.png)

**1)** Position initiale. **2)** Position choisie pour la téléportation.

### Menu principal

![Menu principal](https://github.com/joel-vaucher/HesETE-p2-Vaucher/blob/master/maquettes/maquette_menu.png)

### Choix du niveau

![Choix du niveau](https://github.com/joel-vaucher/HesETE-p2-Vaucher/blob/master/maquettes/maquette_levelsmenu.png)

## [Planning](https://github.com/joel-vaucher/HesETE-p2-Vaucher/blob/master/Planning.xlsx)

## [Spécification détaillé](specification_detaille)

## [Diagrammes UML](https://github.com/joel-vaucher/HesETE-p2-Vaucher/blob/master/Diagrammes.pdf)