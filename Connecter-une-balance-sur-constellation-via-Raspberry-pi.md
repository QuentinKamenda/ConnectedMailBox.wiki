
## Sommaire :
### -Installer la Raspberry et la connecter à constellation	
### -Le module balance hx711
### -Package python
***



## Installer  la Raspberry  et la connecter à constellation : 


Télécharger Raspbian sur le site Raspberry.
Une fois Raspbian lancé, ouvrir l’interface graphique du compte « pi ».
Lancer les lignes de codes suivantes pour mettre à jour votre  Rasbian.

`sudo apt-get update`
`sudo apt-get install rpi-update`


Suivre le tutoriel suivant : https://developer.myconstellation.io/getting-started/ajouter-des-sentinelles/

NB : pour se connecter à une constellation en WI-FI, il est demandé l’URI du serveur. Elle correspond à l’adresse : http://votreAdresseIP:8088/
Pour récupérer votre adresse IP, ouvrez l’invite de commande windows, tapez « ipconfig », puis entrez : 
L'invite de commande retourne les informations suivantes: https://www.dropbox.com/s/8yinv2pprun9799/ipconfig.bmp?dl=0
Les informations sur les adresses IP de votre poste sur ce réseau s’affiche, vous devrez utiliser l’adresse IPv4.
Soit dans le cas présent : http://192.168.0.11:8088/

 
Notez que cette adresse change chaque fois que vous changez de réseau, si c’est votre cas, il vous faudra donc réinstaller la sentinelle.

## Le module Hx711:

Il s’agit d’une cellule de pesage de 0 à 3kg ainsi que d’une carte hx711 : c’est un amplificateur convertisseur digital 24 bits, dont voici la photo: https://www.dropbox.com/s/2okzli7004obryk/Module%20hx711.jpg?dl=0

Ils peuvent être vendus sous la forme suivante, où le plateau supérieur est celui sur lequel la masse est mesurée :

https://www.dropbox.com/s/g8wa797rvqku1es/balance%20et%20hx711%20mont%C3%A9s.bmp?dl=0

Le tutoriel se base sur ce montage (le plateau supérieur peut être remplacé, selon l’utilisation du module dans votre projet).
Branchements:

https://www.dropbox.com/s/se8i0qpxdpb95e5/Branchements%20hx711.jpg?dl=0

Nous utilisons une Raspberry pi 2 modèle B+, les branchements changent en fonction du modèle. Prenez soin de vérifier l’emplacement des broches de votre modèle Raspberry.

## Création du Package Python
Voici le code du package installé sur la sentinelle. Il se base sur un code python récupéré sur ce lien :
https://github.com/ggurov/hx711 faisant fonctionner la balance depuis la Raspberry en python.

Sur Visual Studio, créez un nouveau projet « constellation package python ». Dans le dossier Script, Renommez le fichier « Demo.py » selon vos préférences, puis copiez-y le code suivant :

(NB :Dans les propriétés du package, il faut choisir « copier si plus récent » ou « toujours copier » dans l’option « copier dans le répertoire de sortie », voir comment créer un package python : https://developer.myconstellation.io/getting-started/creez-votre-premier-package-constellation-en-python/ ) 

```python

import Constellation
import time
import numpy
import RPi.GPIO as GPIO
import sys

#Nous avons une Raspberry B+ donc DT sur le pin 29(soit le GPIO 5), SCK sur le pin 31 (soit le GPIO 6).
#(5V sur pin 1 et gnd sur 39 par exemple)
GPIO.setwarnings(False)

class HX711:
    def __init__(self, dout, pd_sck, gain=128):
        self.PD_SCK = pd_sck
        self.DOUT = dout

        GPIO.setmode(GPIO.BCM)
        GPIO.setup(self.PD_SCK, GPIO.OUT)
        GPIO.setup(self.DOUT, GPIO.IN)

        self.GAIN = 0
        self.REFERENCE_UNIT = 1  # The value returned by the hx711 that corresponds to your reference unit AFTER dividing by the SCALE.
        
        self.OFFSET = 1
        self.lastVal = long(0)

        self.LSByte = [2, -1, -1]
        self.MSByte = [0, 3, 1]
        
        self.MSBit = [0, 8, 1]
        self.LSBit = [7, -1, -1]

        self.byte_range_values = self.LSByte
        self.bit_range_values = self.MSBit

        self.set_gain(gain)

        time.sleep(1)

    def is_ready(self):
        return GPIO.input(self.DOUT) == 0

    def set_gain(self, gain):
        if gain is 128:
            self.GAIN = 1
        elif gain is 64:
            self.GAIN = 3
        elif gain is 32:
            self.GAIN = 2

        GPIO.output(self.PD_SCK, False)
        self.read()
    
    def createBoolList(self, size=8):
        ret = []
        for i in range(8):
            ret.append(False)
        return ret

    def read(self):
        while not self.is_ready():
            pass

        dataBits = [self.createBoolList(), self.createBoolList(), self.createBoolList()]
        dataBytes = [0x0] * 4

        for j in range(self.byte_range_values[0], self.byte_range_values[1], self.byte_range_values[2]):
            for i in range(self.bit_range_values[0], self.bit_range_values[1], self.bit_range_values[2]):
                GPIO.output(self.PD_SCK, True)
                dataBits[j][i] = GPIO.input(self.DOUT)
                GPIO.output(self.PD_SCK, False)
            dataBytes[j] = numpy.packbits(numpy.uint8(dataBits[j]))

        #set channel and gain factor for next reading
        for i in range(self.GAIN):
            GPIO.output(self.PD_SCK, True)
            GPIO.output(self.PD_SCK, False)

        #check for all 1
        #if all(item is True for item in dataBits[0]):
        #    return long(self.lastVal)

        dataBytes[2] ^= 0x80

        return dataBytes

    def get_binary_string(self):
        binary_format = "{0:b}"
        np_arr8 = self.read_np_arr8()
        binary_string = ""
        for i in range(4):
            # binary_segment = binary_format.format(np_arr8[i])
            binary_segment = format(np_arr8[i], '#010b')
            binary_string += binary_segment + " "
        return binary_string

    def get_np_arr8_string(self):
        np_arr8 = self.read_np_arr8()
        np_arr8_string = "[";
        comma = ", "
        for i in range(4):
            if i is 3:
                comma = ""
            np_arr8_string += str(np_arr8[i]) + comma
        np_arr8_string += "]";
        
        return np_arr8_string

    def read_np_arr8(self):
        dataBytes = self.read()
        np_arr8 = numpy.uint8(dataBytes)

        return np_arr8

    def read_long(self):
        np_arr8 = self.read_np_arr8()
        np_arr32 = np_arr8.view('uint32')
        self.lastVal = np_arr32

        return long(self.lastVal)

    def read_average(self, times=3):
        values = long(0)
        for i in range(times):
            values += self.read_long()

        return values / times

    def get_value(self, times=3):
        return self.read_average(times) - self.OFFSET

    def get_weight(self, times=3):
        value = self.get_value(times)
        value = value / self.REFERENCE_UNIT
        return value

    def tare(self, times=15):
       
        # Backup REFERENCE_UNIT value
        reference_unit = self.REFERENCE_UNIT
        self.set_reference_unit(1)

        value = self.read_average(times)
        self.set_offset(value)

        self.set_reference_unit(reference_unit)

    def set_reading_format(self, byte_format="LSB", bit_format="MSB"):
        if byte_format == "LSB":
            self.byte_range_values = self.LSByte
        elif byte_format == "MSB":
            self.byte_range_values = self.MSByte

        if bit_format == "LSB":
            self.bit_range_values = self.LSBit
        elif bit_format == "MSB":
            self.bit_range_values = self.MSBit

    def set_offset(self, offset):
        self.OFFSET = offset

    def set_reference_unit(self, reference_unit):
        self.REFERENCE_UNIT = reference_unit

    # HX711 datasheet states that setting the pin on high for a more than 60 microseconds would power off the chip.
    # I used 100 microseconds, just in case.
    # I've found it is good practice to reset the hx711 if it wasn't used for more than a few seconds.
    def power_down(self):
        GPIO.output(self.PD_SCK, False)
        GPIO.output(self.PD_SCK, True)
        time.sleep(0.0001)

    def power_up(self):
        GPIO.output(self.PD_SCK, False)
        time.sleep(0.0001)

    def reset(self):
        self.power_down()
        self.power_up()


Constellation.StartAsync() #fonction qui démarre le code dans la Constellation
hx = HX711(5,6) #choix du GPIO 5 pour la broche DT et du GPIO 6 pour la broche SCK
hx.set_reading_format("LSB", "MSB")
hx.set_reference_unit(113)
hx.set_reference_unit(92)
hx.reset() #fonctions d'initialisation du code de la balance.
hx.tare() #On met la balance à 0

intervalle = int(Constellation.GetSetting("intervalle")) #récupère la valeur de l'intervalle de lecture, choisie dans les setting au déploiement du package
intervalle=0.001*intervalle #on converti l'entier en millisecondes

while Constellation.IsRunning: #début de la boucle
        volt = hx.get_weight(5) #lit la valeur de la balance sur le GPIO 5(c'est une tension)
        mass = 0.124*volt #transforme l'information reçue en grammes (le coefficient change selon la balance, pour le trouver, faire des tests avec une  balance déjà étalonnée ou utiliser des objets dont la masse est connue, puis trouver le coefficient. Attention! ce n'est pas toujours de forme affine!)
        hx.power_down()
        hx.power_up()   #reinitialise les broches GPIO
        time.sleep(intervalle) 

	Constellation.PushStateObject("Balance", mass, "g", lifetime=10*intervalle)
```
```python
Constellation.StartAsync()
```
Après cette fonction, la constellation « lit les lignes de codes ».
```python
while Constellation.IsRunning:
```
Permet de lancer une boucle, tant qu’on est connecté à la constellation. 
```python
Constellation.PushStateObject("Balance", mass, "g", lifetime=10*intervalle)
```

Créé un state object. Le state object est rafraichi à chaque fois que cette fonction est lancée.
Notez que la variable intervalle, qui détermine l’intervalle de temps entre deux mesures, est définie en “Setting”, c’est à dire qu’elle sera choisie au déploiement du package sur la constellation. Cela nécessite d’ajouter une ligne de code dans le fichier PackageInfo.xml de votre solution :

```xml
    <Setting name="intervalle" type="Int32" isRequired ="true" description="Intervalle entre deux lecture de masse en millisecondes" defaultValue="500"></Setting>
```
Cette ligne est à ajouter dans la balise :   <Settings> …  </Settings>

Vous pouvez ajouter des informations complémentaires :

`name`=le nom de l’information qui vous sera demandé au déploiement du package.

`type` =informe sur le type de la variable.

`isRequired` = true : cette information indique que la variable doit nécessairement se voir attribuée une valeur, le package 
ne peut pas être installé dans le cas contraire (cela affichera un petit message d’erreur en rouge) 

`description` = affiche de informations supplémentaires

`defaultValue` = La valeur par défaut, elle s’affichera en grisée au moment de choisir la valeur de l’intervalle.


