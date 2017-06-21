# Prendre une photo (avec une caméra USB) sur Raspberry Pi via Constellation


## 1. Introduction:

La finalité de ce tutoriel est de réussir à utiliser une caméra USB connectée à une Raspberry Pi (elle même connectée à notre Constellation) pour prendre une photo. Dans notre projet de "Boîte aux lettres connectée' par exemple, la caméra servira à prendre une photo du contenu de la boîte lorsqu'un changement est détecté. 

## 2. Installation et mise en place:
### a. Branchements et setup
#### Camera USB

Branchez tout simplement la webcam en USB sur le Raspberry. Il vous faut en suite installer la bibliothèque servant a piloter cette webcam, pour cela allez dans le terminal et tapez la commande suivante `sudo apt-get install fswebcam`.
Si cela n'est pas déjà fait il faut créer 3 dossiers l'un dans l'autre pour se retrouver avec le chemin d'accès suivant: `/home/pi/Documents/FileCamera/Photo/archive`

Enfin il faut aller dans le menu des applications, aller dans `preferences` et `configuration du Raspberry Pi` puis ouvrir l'onglet Interfaces et activer Caméra et SSH. 

> Il ne faut surtout pas supprimer les photos dans le dossier archive car cela pourrait crée des problèmes dans le fonctionnement du programme. 

#### Camera Pi 

Tout d'abord il vous faut brancher la camera pi comme sur la photo ci-dessous. 
![](http://www.pihomeserver.fr/wp-content/uploads/2014/01/Raspberry-Pi-Camera-Branchement-2.jpg)

Si cela n'est pas déjà fait il faut créer 3 dossiers l'un dans l'autre pour se retrouver avec le chemin d'accès suivant `/home/pi/Documents/FileCamera/Photo/archive`

Enfin il faut aller dans le menu des applications, aller dans `preferences` et `configuration du Raspberry Pi` puis ouvrir l'onglet Interfaces et activer Caméra et SSH. 

> Il ne faut surtout pas supprimer les photos dans le dossier archive car cela pourrait crée des problèmes dans le fonctionnement du programme. 

#### Setup LED 

Pour utiliser les LED il faut installer la bibliothèque GPIO, pour cela il faut enter dans le terminal la commande suivante `pip install RPi.GPIO`
si pip n'est pas installé, il faut rentrer les deux commandes suivante dans le terminal pour l'installer.
`wget https://bootstrap.pypa.io/get-pip.py`
`python get-pip.py`

Il faut ensuite modifier deux paramètre dans les configurations du raspberry. Pour cela tapez la commande suivante dans le terminal `sudo raspi-config`. Il vaut ensuite naviguer jusqu'au menu `advanced options` et activer SPI ainsi que I2C puis relancer le raspberry.s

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

