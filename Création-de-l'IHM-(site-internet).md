# Création d'un site internet pour la balance connectée:

`En cours...`

## 1. Introduction:

La finalité de ce tutoriel est de se créer une interface homme-machine qui permettra de visualiser les données intéressantes, liées à notre boîte aux lettre bien évidemment! Cette interface prendra la forme d'une page html (avec un peu de code en AngularJS tout de même!). On y retrouvera notamment la section `Archives` où nous pourrons retrouver les dernières photos prises par notre "Connected MailBox" et également une section plus informative, permettant de récupérer en temps réel le poids du contenu de notre boîte.

L'objectif n'est pas ici détailler chaque ligne de code html/AngularJS mais plutôt d'y identifier quelques parties que vous pourrez modifier à votre guise.

## 2. Création d'un fichier html:

Pour commencer, il faut bien sûr créer le dit fichier html. Pour cela rien de plus simple, il vous suffit de:
1. Créer un nouveau fichier texte 
2. Le renommer et changer son extension en `.html` (nous prenons par exemple `index.html`)


Branchez tout simplement la webcam en USB sur le Raspberry. Il vous faut en suite installer la bibliothèque servant a piloter cette webcam, pour cela allez dans le terminal et tapez la commande suivante `sudo apt-get install fswebcam`.

Enfin il faut aller dans le menu des applications, aller dans `preferences` et `configuration du Raspberry Pi` puis ouvrir l'onglet Interfaces et activer Caméra et SSH. 

> Il ne faut surtout pas supprimer les photos dans le dossier `/var/www/html` car cela pourrait crée des problèmes dans le fonctionnement du programme. 

#### Camera Pi 

Tout d'abord il vous faut brancher la camera pi comme sur la photo ci-dessous:
![](http://www.pihomeserver.fr/wp-content/uploads/2014/01/Raspberry-Pi-Camera-Branchement-2.jpg)

Enfin il faut aller dans le menu des applications, aller dans `preferences` et `configuration du Raspberry Pi` puis ouvrir l'onglet `Interfaces` et activer `Caméra` et `SSH`. 

> Il ne faut surtout pas supprimer les photos dans le dossier archive car cela pourrait crée des problèmes dans le fonctionnement du programme. 

#### Setup LED 

Pour utiliser les LEDs il faut installer la bibliothèque GPIO, pour cela il faut enter dans le terminal la commande suivante `pip install RPi.GPIO`
si pip n'est pas installé, il faut rentrer les deux commandes suivante dans le terminal pour l'installer.
`wget https://bootstrap.pypa.io/get-pip.py`
`python get-pip.py`

Il faut ensuite modifier deux paramètres dans les configurations du raspberry. Pour cela tapez la commande suivante dans le terminal `sudo raspi-config`. Il vaut ensuite naviguer jusqu'au menu `advanced options` et activer SPI ainsi que I2C puis relancer le raspberry.

### c. Installation des Packages sur la Constellation

Le Package nécessaire pour utiliser la caméra sur Constellation est le package 'PackCamera'. 

Vous devez d'abord upload 'PackCamera.zip' manuellement dans le Package Repository, section "upload Packages". Un simple Drag & Drop suffit.
Il faut enfin déployer le dit Package sur notre sentinelle, en l’occurrence la Raspberry Pi. 

## 3. Fonctionnalités
### Messages Callbacks:

`TakePhoto` : Prend la photo (allume les LEDS, prend la photo, eteind les LEDs)

`Allume`    : Allume les LEDs

`Eteind`    : Eteind les LEDS

### State Objects:

_(null)_

