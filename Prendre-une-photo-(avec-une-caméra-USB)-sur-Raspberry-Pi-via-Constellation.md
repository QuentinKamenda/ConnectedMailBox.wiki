# Prendre une photo (avec une caméra USB) sur Raspberry Pi via Constellation


## 1. Introduction:

La finalité de ce tutoriel est de réussir à utiliser une caméra USB connectée à une Raspberry Pi (elle même connectée à notre Constellation) pour prendre une photo. Dans notre projet de "Boîte aux lettres connectée' par exemple, la caméra servira à prendre une photo du contenu de la boîte lorsqu'un changement est détecté. 

## 2. Installation et mise en place:
### a. Branchements et setup

Branchez tout simplement la webcam en USB sur le Raspberry. Il vous faut en suite installer la bibliothèque servant a piloter cette webcam, pour cela allez dans le terminal et tapez la commande suivante `sudo apt-get install fswebcam`.

### b. Installation des fichiers sur la Raspberry

Dans un premier temps, il vous faut installer le dossier "FileCamera" (contenant les fichiers bash) directement dans le dossier "Documents" de la Raspberry.

Dans le dossier `/home/pi/Documents/FileCamera` vous devriez maintenant avoir le dossier `photo` et les fichiers `allume.sh`, `eteind.sh` et `camera.sh`.

> C'est dans le dossier `photo` que la(les) photo(s) prise(s) seront enregistrées.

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

