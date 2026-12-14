# Entrée 1 – La signification de la borne et le début du UI

**Projet d'équipe :** machine à sous interactive (ESP32 + Circuit Playground Express)
**Période :** du 5 au 20 novembre 2026
**Ma partie :** le sens de la borne et son interface (UI)

## Contextualisation : ce que la borne veut dire
Notre borne est une **critique du jeu de hasard**. Elle reprend tous les codes d'une machine à sous : on insère un jeton imprimé en 3D, on tire un manche, trois rouleaux tournent. Mais aucun argent réel n'est en jeu et, même quand on gagne, le ticket affiche **« 0 ¤ »**. Chaque partie se termine par le même message : **« La maison gagne. »**

L'idée, c'est de faire vivre au joueur la mécanique du jeu de hasard (l'attente, l'espoir, le presque-gain) pour qu'il en ressente le vide. Même quand on gagne, on ne repart avec rien.

Le nom vient de cette intention. Dans mes croquis, j'ai exploré plusieurs pistes de noms qui désignent tous la personne qui se fait avoir :
- **Verlust** : « perte » en allemand
- **Mark** : la cible d'une arnaque
- **Patsy** : le bouc émissaire, celui qui se fait duper

Ça a mené à **« Patsy's house »** : le joueur entre dans une maison où il est déjà le perdant.

L'installation suit la même logique d'isolement. La machine est placée dans un angle de la salle, fermée par des rideaux noirs, sur un socle drapé, avec une chaise d'antiquaire devant. Le joueur est seul face à la machine.

![Croquis des noms et de l'installation](croquis_installation.jpg)
*Mes pistes de noms (en haut) et le croquis de l'installation : rideau noir, socle drapé, machine, écran, manche et chaise.*

## Début du UI : de la façade de casino à la scène de théâtre
Notre première interface reprenait la façade classique d'une machine à sous : néons, chrome, manche. On l'a abandonnée parce qu'elle célébrait le casino au lieu de le critiquer.

On l'a remplacée par une **scène de théâtre usée**. Le jeu devient un spectacle, et le joueur, un spectateur qui croit participer :
- **Rideaux fermés** pendant l'attente (« Insérez un jeton »)
- **Rideaux ouverts** sur un cadre doré à trois rouleaux pendant le jeu

![Décor rideaux fermés](decor_rideaux_fermes.jpg)
*Écran d'attente : rideaux fermés.*

![Décor rideaux ouverts](decor_rideaux_ouverts.jpg)
*Écran de jeu : rideaux ouverts sur le cadre doré.*

Sur cette scène, on a ajouté un **corbeau animé** qui joue le rôle de la « maison ». Il hoche la tête au repos, guette les rouleaux, ricane quand on perd et croasse quand on gagne. C'est lui qui se moque du joueur.

La première version jouable de la page (19-20 novembre) avait :
- un jeton (touche J) et un manche (touche M) pour tester sans la borne ;
- le ticket imprimé à « 0 ¤ » ;
- un compteur « Depuis l'ouverture » ;
- au gain : écran rouge et brume simulée pendant 3,5 s, en écho à la vraie brume de l'humidificateur dans la borne.

## Réflexion
Ce que je retiens de cette étape : le UI n'est pas qu'un habillage, c'est lui qui porte le message. La même mécanique de jeu, présentée avec des néons, devient une vraie machine à sous. Présentée comme un théâtre avec un corbeau moqueur, elle devient une critique.
