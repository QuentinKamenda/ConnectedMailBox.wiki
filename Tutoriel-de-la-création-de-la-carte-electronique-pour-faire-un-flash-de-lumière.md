## > PRÉREQUIS 
•	2 LEDs Blanches alimenté en 3.3v

•	Un transistor BC547

•	2 Résistances de 67 Ohms

•	1 Résistances de 2.7 KOhms

Toute autre matériel utilisé, engendra à faire de nouveaux calculs expliqué ci-dessous.

## ***Commençons à travailler***

Nous allons donc faire un flash pour une bonne prise de photo de notre camera. En effet, dans une boite aux lettres, il fait plutôt sombre et y ajouter un peu de lumière pendant la prise d’une photo ne sera pas de trop.
Nous allons donc faire un circuit de ce style-là :   

https://www.dropbox.com/s/7lekiw3g9th8m08/sch%C3%A9ma%20des%20LEDs.JPG?dl=0

La Raspberry sur la pin 2 peut fournir au maximum 5V avec un ampérage assez élevé pour alimenter nos LEDs alors que les autres GPIO d’une Raspberry fournissent un courant de 3.3v et sont très limités en ampérage… Cela est donc à éviter.
Dans notre cas, nous avons pris 2 LED blanches qui consomme un courant de 3.3V, nous les avons donc mis en dérivation pour pouvoir toutes les allumer avec une luminosité convenable.
La sortie 5v de la pin 2 est une sortie 5v constant or nous voulons avoir un « flash » seulement quand nous allons prendre une photo, laisser allumer les LEDs tous le temps est inutile.
Pour cela, nous installons un transistor qui va servir d’interrupteur pour laisser passer le courant quand seulement nous en avons besoin.
Bon commençons à choisir nos résistances R1/R2. Pour cela alimenter votre LED avec un courant 5v et visualiser quand vous pensez avoir une luminosité suffisante, et retenez l’intensité qui circule dans le circuit soit avec un ampèremètre soit avec la loi d'Ohm U= R*I.
Pour ce qui est de R3 cela se complique un peu…
Il va valoir découvrir le « Beta » de votre transistor ou sous son autre nom qui s’appelle « DC Current Gain ».
Une fois que vous le visualisez sur la datasheet, prenez le pire des cas donc le nombre le plus grand.
Bon commençons les calculs :

https://www.dropbox.com/s/pjwt1q29dus3c1y/explication%20transistor.JPG?dl=0

Ucommande dans notre cas est 3.3v.

Uchute est 0.6v ce qui est la consommation  en courant du transistor en moyenne.

Schéma fait avec : https://wiki.mdl29.net/lib/exe/fetch.php?media=elec:cours_transistor.pdf

La valeur de la résistance trouvée n’est pas encore la résistance recommandée. En effet, le Gain prit est un gain dans le pire des cas et en plus notre transistor n’est pas en mode « interrupteur » car il n’est pas saturé.  Et cela à une très forte influence sur l’intensité des LEDs car cela limite l’intensité.
Ce que je vous conseille donc c’est de divisé cette résistance par 2, personnellement pour une bonne luminosité je l'ai divisé par 5 et de visualiser dans quel cas, la luminosité est suffisante.
Voilà, vous avez tous les éléments pour crée ce circuit sur votre breadbord.

Nous avons plus que à brancher la sortie 5v sur la pin 2, la masse sur la pin 6 et enfin la pin 3.3v étant la GPIO17 sur la pin 11. 
![](http://webofthings.org/wp-content/uploads/2016/10/pi-gpio.png)


Et cela vous donnera un circuit de ce style-ci : https://www.dropbox.com/s/y51oh40voo7cl61/photo%20du%20montage.jpg?dl=0

Il vous restera plus que à faire une jolie carte proprement pour que cela ne fasse pas moche dans votre boite aux lettres.


ENJOY 