Welcome to the server-install wiki!

objectif 

NAS : omv
Camera setup et controle des evts
Python script qui controle l'alarme, la desactive si necessaire etc.
Webpage qui gere mes infos (sncf, mail, calendar, sensors locaux)

services : ssh, ftp, nas w/ raid, smb, media stream (flex !?!)

0. Installation physique
	current settings :
		baie 1 : vide
		baie 2 : ssd system
		baie 3 : vide
		baie 4 : 3to 1 data

	prevision :
		baie 1 à 3 : 3to 1, 2 et 3
		baie 4 : 4to
		lecteur optique : ssd en raid0 seul dedans cf atelier du geek

	swap : 1 seule partition sur un des dd ou 4 partitions = 1 / dd 
		pas de swap sur ssd

	si probleme :
		booter sur le live usb de GParted (Gnome Partition Edition)
		changer, appliquer
		monter le disque systeme, editer /etc/fstab en ajoutant les descriptifs à la main
		une fois booté, changer les descriptifs selon les infos uuid

1. Fresh Install ZM, OMV

Principe : debian server (full) avec openmediavault. Il fait nas et gestion des cameras (pas encore config)

	0. 	
	apt-get update
	apt-get install ntp 
	#setup manuel de europe paris

avantages : une seule machine qui centralise les fichiers, dans des disques à part, accessibles directement
les sauvegardes locales iront là aussi

inconvenients : tous les fichiers dans une seule machine. un peu galere à setup (pour l'instant, une fois maitrisé ça ira plus vite)


	locals : anglais
	pays : uk

	TZ : 

	1. enable ssh

			to enable SSH login for a root user on Debian Linux system you need to first configure SSH server. Do
		nano /etc/ssh/sshd_config 
			and change the following line:
				FROM:
				PermitRootLogin without-password
				TO:
				PermitRootLogin yes
			Once you made the above change restart your SSH server:
		/etc/init.d/ssh restart
				[ ok ] Restarting ssh (via systemctl): ssh.service.

	2. installs

	apt-get update
	apt-get upgrade
	
	apt-get install git

	--

	3. ZoneMinder 1.29 ####################### ABANDONNE #############################

		3.0
		apt-get install mysql-server
		apt-get install apache2

		3.1 install zoneminder 
		http://zoneminder.readthedocs.io/en/stable/installationguide/debian.html#easy-way-debian-jessie
		commencer à step 3.

		3.2 rpicamera :	
			add monitor
			Config : remote

			Source : 
			hostname 192.168.0.30
			port : 8081
			width : 768
			height : 1024
			cocher en bas pour l'url machin qui se transmet

			should work

	4. openmediavault ################ MOINS d'etapes car pas ZONEMINDER #############

		Install OpenMediaVault on Debian Jessie
		echo "deb http://packages.openmediavault.org/public erasmus main" > /etc/apt/sources.list.d/openmediavault.list
		apt-get update
		# apt-get update is working, but gives a warning:
		# W: GPG-Error: http://packages.openmediavault.org erasmus InRelease: The following signatures could not be verified because the public key is not available: NO_PUBKEY 7E7A6C592EF35D13
		# Maybe you get a similar warning, I translated from german to english
		# You can solve this warning with:
		wget -O - http://packages.openmediavault.org/public/archive.key | apt-key add -
		# before you do
		apt-get update
		# found: http://forums.openmediavault.org/index.php/Thread/10826-Guide-Howto-install-OpenMediaVault-on-Debian-8-x-Jessie-TESTING-EXPERIMENTAL/
		apt-get install openmediavault-keyring postfix
		apt-get update

		# charger l'iso de Jessie !!!!!!!!!! cmt faire sur une machine sans lecteur ?

		apt-get install openmediavault <------------------------------------------------------------------ ERROR ****
		
		# ERROR ***

		Errors were encountered while processing:
		 nginx-full
		 nginx
		 openmediavault


		# apache2 empeche nginx de se lancer ! il est installé mais est bloqué par apache2, on le vire ! a tester : on le desactive
		# ERROR *** FIN

		apt-get remove --purge apache2

		# l'installation se poursuite !
		omv-initsystem  
		reboot
		omv-firstaid

		#chrome : hostname (admin, openmediavault) - enable ssh

	5. ZM puis OMV
		reprise sur image CURRENT apres 3.
		test des trucs de 4.

		...
		apt-get install openmediavault <------------------------------------------------------------------ ERROR ****
		
		# ERROR ***

		meme erreur
		#apache2 tourne on l'arrete
		systemctl stop apache2 
		apt-get install openmediavault
		#ca passe....
		omv-initsystem  
		reboot
		systemctl status apache2
		# loaded
		# dead

		omv-firstaid

		# chrome : hostname : OMV RUNNING - enable SSH
		# chrome : hostname/zm : ZM DEAD

		# ici les 2 softs sont installés correctement mais, comme apache2 se lance pas, impossible d'avoir ZM
		# pour recap : OMV utilise ngnix, ZM utilise apache2
		# test des solutions proposées pour activer les deux. L'ordre et les versions étant différents, ça va sans doute chier

		# chrome : hostname : general port : 10002 <----------- OMV sera sur 10002
		systemctl start apache2

		# et ca marche
		# chrome : hostname:10002 = OMV
		# chrome : hostname/zm = ZM

	SNAPSHOT dans Qdeb-2-OMV+ZM

6. Share
	le disque 0 est le systeme
	le disque 1 est dans /media/aezerzerz...

	créer un lien symbolique qq part
	sudo ln -s /media/azezaeaz... /media/data

	TODO :
	reprendre de 0 avec le raid
	3 disques en pool


7. Extension OMV
	
	1. activer les extensions de OMV Extras 3 : http://omv-extras.org/joomla/index.php/guides INSTALLATION
	2. Clients Torrent :
		Deluge
			créer un dossier torrent dans /media/azeaerzer
			donner les droits à deluge : 
				$ /media/data/data$ sudo chown deluge-daemon /media/data/data/torrent
			configurer dans le webclient deluge les dossiers
			idéalement : ajouter un client déluge windows synchronisé avec le webclient omv


	3. omvbackup
	4. backup fichiers perso

8. controle a distance
	a 	reglages putty : loader Q nas, changer l'ip, taper autre nom, sauvegarder
	b 	$ installer le plugin OMV remotedesktop
		realvnc : 192.168.0.50:1

9. motioneye
	Il faut installer motioneye.
	pas motion, ni motioneyeos

	motioneye : webserver tournant sur nginx qui récupère les caméras streamant sur le réseau (ou locale ! :) !
	
		1.	installation : https://github.com/ccrisan/motioneye/wiki/Install-On-Debian
		2.	setup : http://localhost:8765 login : admin, pswd : blank 

			ajouter camera : Net machin camera : 192.168.0.30:8081 (ajouter les auths ?!)
			changer pswd
			changer nom : "Entree - rpi2"
			changer target directory (si necessaire)
			changer encodage video en " MPEG4 (.avi) "
			changer sensibilité : 0.5%
			changer maximum length : 300
			changer preserve files (video et picture) : for a month

		3.	créer un dossier dans /home/quentin/datadrv/motion/
	créer des sous dossiers log, conf, media, run

	faire la manip permettant de lancer motion avec l'user par défaut quentin : https://github.com/ccrisan/motioneye/wiki/Running-As-Normal-User

	donner les droits : sudo chmod 777 /home/quentin/datadrv/motion <- à ameliorer pour virer droits d'execution et donner à windows la possibilite d'effacer les fichiers

	probleme :
		motion genere trop de fichiers : 3.3g pour jour où j'étais absent. REDUIRE.
		/home/quentin/datadrv/motion/media/2016-12-12
		du -h -c *.avi .|tail -2
		avi : 2.5G    
		jpg : 841M 
		total : 3.3G

		evaluation 4G / j = 120G / mois pour une camera, ~500G / mois pour 4 cameras...

	solutions : réduire la sensibilité, séparer, ne pas toucher qualité
	modifs :
		sous dossiers date/vid/heure et date/pic/heure ou /vid/date/heure et /pic/date/heure
		ajout de qq frames avant/apres
		diminution sensibilité à 2%
	bilan le lendemain à 21H30
		109M    ./vid
		361M    ./pic
		469M    .



10. raid ?!? 
	raid5 : 3 dd nécessaires ! même taille ? meme age etc. ?
	zfs + raid zero
	raid10 : parait plus commode mais moins vaste
	ou une seule pool sans raid
	ou btfs


	best : 
	2 pools : 4to = zoneminder/motion, pool 10to = data (media, backup, perso mirror)
	OU
	1 pool : zm/motion, data
	next month 2dd.

	problemes :
	ZFS demande bcp de ram
	btrfs semble compliqué, encore jeune...
	solution simple et bien supportée : 4 disques identiques, 3x 3to
	mdadm raid 5 ; ext4 fs
	créer les share, ajouter à windows ceux nécessaires

	moins cher et va fonctionner de suite :
	http://forum.openmediavault.org/index.php/Thread/7529-How-to-share-your-data-across-Drives-with-symlinks-and-no-pooling/

11. backup system with clonezilla
	http://forum.openmediavault.org/index.php/Thread/11220-Headless-Backup-of-the-System-Drive-with-Clonezilla/