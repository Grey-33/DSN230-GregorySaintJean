# Entrée 2 – La finalisation du UI, les changements et la bannière

**Projet d'équipe :** machine à sous interactive (ESP32 + Circuit Playground Express)
**Période :** du 23 novembre au 10 décembre 2026
**Ma partie :** le sens de la borne et son interface (UI)

## Les changements dans le UI
Le 23 novembre, on a remplacé les éléments temporaires de la page par nos propres assets, faits dans Illustrator. Le fichier .ai est arrivé abîmé : on a donc travaillé à partir de captures d'écran de nos symboles et de notre planche de poses, qu'on a détourées.

**Les symboles des rouleaux :** 7, rubis, trèfle, dé et haut-de-forme. On les a aussi un peu plus espacés dans les rouleaux.

![Les 5 symboles](symboles.png)

**Le corbeau :** il est maintenant représenté en pied, avec son haut-de-forme, et découpé en 4 calques (corps, tête avec chapeau, bec inférieur, collerette) pour pouvoir l'animer. Il a 5 poses tirées au hasard, jamais deux fois la même de suite : il parle, se penche vers le joueur, baisse la tête vers les rouleaux, ricane la tête renversée et croasse au gain. Quand le joueur perd, il fait un **clin d'œil** avec une petite étoile dorée.

![Le corbeau](corbeau.png)

**Un essai qu'on a annulé :** on a testé un « presque-gain » où le corbeau vole un symbole une fois sur quatre. On l'a retiré.

## L'interface du 23 novembre
![Écran d'attente](ecran_attente.jpg)
*Attente : rideaux fermés, « Insérez un jeton », crédit et gain à 0.*

![Écran de perte](ecran_perte.jpg)
*Perte : il reste 3 spins et le corbeau fait son clin d'œil.*

![Écran de gain](ecran_gain.jpg)
*Gain (probabilité forcée à 100 % pour la capture) : trois trèfles, teinte rouge, brume et « Gagné ?! ». Même là, on ne gagne rien.*

## 10 décembre : l'accident et la version de secours
Le jour de la présentation finale, pendant qu'on peinturait la borne physique, de l'eau est tombée sur l'ordinateur et sur la machine à brume (l'humidificateur), qui a fumé. On a perdu les deux : la machine à brume et l'ordinateur qui contenait la **version finale du jeu**.

On a dû revenir à la dernière version du UI qu'on avait encore, la récupérer et la modifier en vitesse avant la présentation. Malheureusement, la version présentée n'avait **plus de brume au gain**, alors que c'était un des effets clés de la borne.

## Le nom final et la bannière : House of Crows
Avec l'arrivée du corbeau comme personnage central, le nom a évolué : **« Patsy's house »** est devenu **« House of Crows »**. La « maison » qui gagne toujours, c'est maintenant celle des corbeaux, et le joueur entre chez eux.

J'ai créé la bannière de la borne pour qu'elle reprenne l'univers de la page :
- une **enseigne de cabaret ancien** bordée d'ampoules, comme une devanture de théâtre ou de foire ;
- un fond **bordeaux rayé** qui rappelle les rideaux de scène ;
- une **typographie de style victorien** dorée et crème, avec des ornements ;
- une **texture usée et écaillée**, cohérente avec la scène de théâtre vieillie et la chaise d'antiquaire.

![Bannière House of Crows](banniere_house_of_crows.png)

## Réflexion
L'évolution la plus importante, c'est que le corbeau est passé d'un détail du décor à l'identité de tout le projet, jusqu'au nom. Ça m'a montré qu'un projet de design peut changer de direction en cours de route quand un élément prend plus de sens que prévu. Je voulais que tout (la page, la bannière, l'installation) raconte la même histoire : une maison élégante mais décrépite, où le joueur perd toujours, même quand il croit avoir gagné.

L'accident du 10 décembre m'a aussi appris une leçon très concrète : il faut **sauvegarder ailleurs que sur un seul ordinateur** (GitHub, cloud) et garder l'électronique loin des liquides pendant la fabrication. C'est la deuxième fois dans ce cours que je perds du travail à cause d'un ordinateur (j'avais déjà perdu mes codes des Modules 1 et 2). Avoir une version antérieure du UI sous la main nous a quand même permis de présenter un projet fonctionnel.
