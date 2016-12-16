# objectif 

* NAS : omv
* Camera setup et controle des evts
* Python script qui controle l'alarme, la desactive si necessaire etc.
* Webpage qui gere mes infos (sncf, mail, calendar, sensors locaux)
* services : ssh, ftp, nas w/ raid, smb, media stream (flex !?!)

## Hardware
	current settings :
		baie 1 : vide
		baie 2 : vide
		baie 3 : vide
		baie 4 : 3to 1 data
                lecteur optique : ssd
                usb interne : grub bootloader dirigé vers le ssd


	prevision :
		baie 1 à 3 : 3to 1, 2 et 3
		baie 4 : 4to
		lecteur optique : ssd

	swap : 1 seule partition sur un des dd ou 4 partitions = 1 / dd 
		pas de swap sur ssd

## booter
### si problème partitions :

1. booter sur le live usb de GParted (Gnome Partition Edition)
2. changer, appliquer
3. monter le disque systeme, editer /etc/fstab en ajoutant les descriptifs à la main
4. une fois booté, changer les descriptifs selon les infos uuid

### si le serveur refuse de booter sur le ssd
1. booter sur supergrub
2. choisir la partition linux
3. reinstaller grub sur une clé usb
4. defaire le supergrub et rebooter
