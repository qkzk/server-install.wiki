# motioneye
Gestion des caméras, en particulier celles du raspberry.
Tourne sur nginx comme OMV, donc ne demande pas d'installation d'apache2

## Installation
Il faut installer motioneye. pas motion, ni motioneyeos

1. [tuto d'installation](https://github.com/ccrisan/motioneye/wiki/Install-On-Debian)
1. accès : <http://localhost:8765> login : admin, pswd : blank 
    * 	ajouter camera : Net machin camera : 192.168.0.30:8081 (ajouter les auths ?!)
    * 			changer pswd
    * 			changer nom : "Entree - rpi2"
    * 			changer target directory (si necessaire)
    * 			changer encodage video en " MPEG4 (.avi) "
    * 			changer sensibilité : 0.5%
    * 			changer maximum length : 300
    * 			changer preserve files (video et picture) : for a month

1.	créer un dossier dans /home/quentin/datadrv/motion/
1.	créer des sous dossiers log, conf, media, run
1.	faire la manip permettant de lancer motion avec [l'user par défaut quentin](https://github.com/ccrisan/motioneye/wiki/Running-As-Normal-User)  
1.	donner les droits : sudo chmod 777 /home/quentin/datadrv/motion 
    à améliorer pour virer droits d'exécution et donner à windows la possibilité d'effacer les fichiers    

##	probleme de taille des enregistrements

motion génère trop de fichiers : 3.3g pour jour où j'étais absent. REDUIRE.  
`/home/quentin/datadrv/motion/media/2016-12-12`  
`du -h -c *.avi .|tail -2  `  
`avi : 2.5G  `  
`jpg : 841M  `  
`total : 3.3G`
  
évaluation 4G / j = 120G / mois pour une camera, ~500G / mois pour 4 cameras...
  
solution : réduire la sensibilité, séparer, ne pas toucher qualité
  
modifs :  
* sous dossiers date/vid/heure et date/pic/heure ou /vid/date/heure et /pic/date/heure
* ajout de qq frames avant/apres
* diminution sensibilité à 2%
bilan le lendemain à 21H30  
`109M    ./vid`  
`361M    ./pic`  
`469M    .`