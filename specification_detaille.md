# Spécification détaillé

## Map

La map possède les terrains suivants :  

Sol horizontale (plateforme)
Mur verticale (obstacle)

Le joueur peut marcher sur le sol et meure instantanément s'il entre en contact avec le mur.

## Déplacement

Le déplacement horizontal est géré d'une manière différente selon la version.  
Pour le déplacement vertical, lors que le personnage n'est pas en collision avec un sol, il tombe.

### Version 1

Le personnage reste toujours à la même distance horizontal sur l'écran. Sa position change uniquement logiquement avec le déplacement des élements du décors.

### Version 2

Le personnage n'est plus figé sur l'écran, mais il avance plus vite ce qui oblige le joueur à le téléporter de temps en temps vers l'arrière

### Version 3

Cette version n'est pas prioritaire.
Le personne s'arrete si il dépasse les 3/4 de l'écran et recommence de courir à la moitié.

## Téléportation

Avec un clic de souris, le joueur se téléporte à l'endroit du clic.
La téléportation est juste un changement de la position absolu du joueur. Cependant, le déplacement horizontale est également appliquer à l'écran.  
Si le joueur clique sur un Sol ou un Mur, la téléportation ne se fait pas.

### Amélioration possible

Le temps de rechargement du saut pourrait dépendre de la distance du saut.

## Changement de gravité

Lorsque le joueur appuie sur la barre espace, il inverse le sens de chute du personnage (changement de gravité).  
Ce pouvoir aura aussi un temps de rechargement.  


## Ecran de Menu

Le memu permet de choisir entre "commencer une partie"/"continuer la partie" et "quitter".  
La pause amène sur ce menu.

## Score

Le Score est calculer avec la distance parcourue et le nombre de saut utilisé.




