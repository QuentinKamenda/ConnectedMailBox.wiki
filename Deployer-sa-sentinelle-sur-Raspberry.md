Tutoriel pour la création d’une sentinelle sur Raspberry

Télécharger Raspbian sur le site Raspberry 

Une fois Raspbian lancé et vous êtes avec l’interface graphique du compte « pi »

Lancer ces lignes de codes pour mettre à jour votre  Rasbian

`sudo apt-get update`

`sudo apt-get install rpi-update`

Ceci n’est pas nécessaire mais préférable car nous avons eu des problèmes pour installer la sentinelle sans sur certain 
essais.
Ensuite, je vous renvoie sur le site de monsieur Warren :

https://developer.myconstellation.io/getting-started/ajouter-des-sentinelles/

Pour ce qui est de l’adresse URL de votre serveur si vous avez créé un serveur local sur votre PC :
-	Connecté votre Raspberry en WIFI au même point d’accès que votre serveur PC
-	Ouvrez l’invite de commande sur votre serveur 
-	Taper « ipconfig »
-	Rentrer dans votre Raspberry l’URL : http://<IP du serveur>:8088

