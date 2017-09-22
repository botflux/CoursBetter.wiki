# I2C

## Detecter un périphérique:

Effectuer la commande:
`i2detect 1`

La liste des périphérique sera afficher sous la forme d'un tableau d'adresse.

![image](http://www.zupimages.net/up/17/38/67vq.png)

## Lire un registre:

`sudo i2cget -y 1 adresse registre b`

adresse = adresse du périphérique en héxadécimal, \n
registre = adresse du registre en hexadécimal.

Exemple: `sudo i2cget -y 1 0x48 0x01 b`

## Ecrire dans un registre:

`sudo i2cset -y 1 adresse registre valeur b`

adresse = adresse du périphérique en héxadécimal,\n
registre = adresse du registre en héxadécimal, \n
valeur = valeur à écrire dans la case du registre à l'adresse du périphérique spécifié.