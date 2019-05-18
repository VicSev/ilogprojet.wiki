# **Welcome to the ilogprojet wiki!**

Ce wiki présente le fonctionnement de notre projet ILOG 2019. Il s'agit du sujet 12 : **_visualisation de vecteurs de mots_**.
Après avoir cité les pré-requis, une documentation utilisateur et technique sont fournies. On trouve à la fin des perspectives d'évolution.

# Pré-requis

Importer la bibliothèque [d3.js](https://github.com/VicSev/ilogprojet/blob/master/html/scripts/d3.js) dans la projet

> Les fichiers [nv.d3.min.js](https://github.com/VicSev/ilogprojet/blob/master/html/scripts/nv.d3.min.js) et [tsne.js](https://github.com/VicSev/ilogprojet/blob/master/html/scripts/tsne.js) ne sont pas utilisés actuellement mais pourront l'être à des fins d'améliorations du projet.

# Documentation utilisateur

La documentation utilisateur présente le fonctionnement de l'application en passant par :
- [le démarrage](https://github.com/VicSev/ilogprojet/wiki/Home/_edit#d%C3%A9marrage)
- [la visualisation des données](https://github.com/VicSev/ilogprojet/wiki/Home/_edit#visualisation-des-donn%C3%A9es)
- [la recherche des données](https://github.com/VicSev/ilogprojet/wiki/Home/_edit#recherche)

## Démarrage

Voici comment se présente l'application au démarrage de celle-ci:

![](https://github.com/VicSev/ilogprojet/blob/master/images/demarrage.PNG)

Pour charger des données, il suffit d'importer un fichier tsv et d'appuyer sur le bouton **Load dataset**.

### Import du fichier

Pour importer un fichier, il suffit de cliquer sur **parcourir** et d'aller chercher le fichier à charger.

![](https://github.com/VicSev/ilogprojet/blob/master/images/parcourir.PNG)

Le fichier est au format .tsv (Tab Separated Values). Dans notre exemple, il est composé de trois colonnes (en fait 4):
1. la composante en x [-1,1],
2. la composante en y [-1,1],
3. le label du mot,
4. (un espace, car la conversion en objet javascript ne se fait pas bien sur la dernière colonne).

![](https://github.com/VicSev/ilogprojet/blob/master/images/fichierTSV.PNG)

Dans notre exemple, les coordonnées des points dans le fichiers sont comprises dans l'intervalle [-1,1]. Nous verrons dans la documentation technique que l'on peut adapter le code si cela n'est pas le cas en pratique.
> un nombre float s'écrit avec un point et non une virgule.

### Charger les données

Voici ce qu'il se passe après avoir cliqué sur **Load dataset** :

![](https://github.com/VicSev/ilogprojet/blob/master/images/loadDataset.PNG)

Les points s'affichent dans la zone prévue à cet effet. De plus, les dimensions du cadre s'adaptent en fonction de la taille de la fenêtre pour éviter les ascenseurs. 

## Visualisation des données

### Clic et passer la souris

Lorsque l'on passe la souris sur les points, le label du mot correspondant s'affiche à côté. Il disparaît lorsque la souris n'est plus sur lui.

On peut cliquer sur un point pour le coloriser en bleu et afficher son label. Ces voisins les plus proches (ici fixé à 2) sont colorisés en orange. 

![](https://github.com/VicSev/ilogprojet/blob/master/images/clic.PNG)

### Tableau de caractéristiques

Le tableau de caractéristiques présent à gauche de l'écran indique toutes les données du point sélectionné:
- les coordonnées sur le graphique (recalculées),
- le label,
- les coordonnées initiales (celles du fichier .tsv),
- le label des plus proches voisins dans l'ordre de proximité décroissante (du plus proche au plus éloigné),
- les futures données (non présentes ici).

## Recherche

Il y a peu de points dans notre exemple. Mais en pratique, ils se comptent par milliers !
Une barre de recherche permet de sélectionner directement le point voulu, toujours en indiquant ses proches voisins. 

> Il faut cliquer sur le bouton **Search** (appuyer sur Entrée ne fonctionnera pas).

![](https://github.com/VicSev/ilogprojet/blob/master/images/recherche.PNG)

# Documentation technique

Dans cette partie, nous étudierons le fichier [points.js](https://github.com/VicSev/ilogprojet/blob/master/html/scripts/points.js). Le fichier .html avec lequel il interagit est [index.html](https://github.com/VicSev/ilogprojet/blob/master/html/index.html).

## Import du fichier

Pour récupérer les données présentes dans le fichier importé, on utilise les fonctions suivantes:
- **readDataFromFile()**: utilise un FileReader pour lire le fichier.
- **tsvJSON(text)**: convertit du texte en objet javascript.

> si l'on souhaite lire un fichier au format .csv, il suffit de changer les lignes suivantes:

`var headers=lines[0].split(",");`

`var currentline=lines[i].split(",");`

## Dimensionnement

La fonction **createGraph(dataset)** va créer l'object svg destiné à afficher les points du dataset passé en paramètre:
1. Calcul des dimensions de l'objet svg en fonction de la taille de la fenêtre.
2. Appliquer ces dimensions à la card (objet HTML) qui le contiendra.
3. Changer l'échelle des coordonnées des points de la dataset chargée (appel de la méthode **changeDatasetCoordinates(dataset, w, h)**. 
4. Créer l'objet svg avec d3.js.

Actuellement, le code considère que les coordonnées des points sont comprises entre -1 et 1. Il suffit de changer cette fonction pour adapter [voir doc](https://www.tutorialspoint.com/d3js/d3js_scales_api.htm).

## Proches voisins

Pour trouver et afficher les proches voisins, on utilise les méthodes suivantes:
- **getNearest(d, limit)**: retrouve les proches voisins (limit étant le nombre de voisins),
- **ColorizeNearest(tab)**: colorise en orange les points voisins,
- **getDistanceEuclidienne(d1, d2)**: calcule la distance euclidienne entre les point d1 et d2.

## Recherche

Pour effectuer la recherche d'un mot en le tapant, on a besoin des méthodes suivantes:
- **searchWord()**: sélectionne le mot recherché à partir de la barre de recherche (élément HTML),
- **labelToData(label)**: récupère les données (x,y,label, etc.) à partir d'un label (String).

## Clic et souris

La bibliothèque D3.JS facilite l'interaction avec la souris. Il suffit de rentrer des fonctions en paramètres lors de la création de l'objet svg.

```
//Create SVG circle
svg.selectAll("circle").data(dataset).enter()
   .append("circle")
   .attr(circleAttrs)
   .on("click", handleMouseClick)
   .on("mouseover", handleMouseOver)
   .on("mouseout", handleMouseOut);
```

Soit les méthodes suivantes:
- **handleMouseClick()**: action au clic (appel de selectWord()),
- **handleMouseOver()**: action au passage de la souris,
- **handleMouseOut()**: action à la sortie de la souris.

- **selectWord()**: applique la colorisation et la mise à jour de l'affichage du tableau des caractériques.

# Perspectives d'évolution

- curseur pour ajuster le nombre de voisins,
- zoom et dézoom,
- réduction de dimension,
- affichage responsive lors du resize de la fenêtre sans avoir à cliquer sur "Load dataset",
- séparer les data des metadata dans des fichiers tsv différents.
