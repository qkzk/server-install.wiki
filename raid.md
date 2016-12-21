# raid ?!? 

## quelques infos sur les configs envisagées

1.	raid5 : 3 dd nécessaires ! même taille ? meme age etc. ?
2. 	zfs + raid zero : IMPOSSIBLE : bcp de ram
3.	raid10 : IMPOSSIBLE trop de doublons
1.	ou une seule pool sans raid : POSSIBLE
1.	ou btfs : COMPLIQUE


## Solutions retenues 
- mdadm raid 5 ; ext4 fs ; 10to = data (media, backup, perso mirror)  
- disque 4to = zoneminder/motion (plus tard)

## Installation (si le raid est retenu...)
1. S'il existe déjà une partition sur un des disques, l'enlever avec **dparted** (enlever la clé de grub, booter sur dparted).
1. Dans OMV, **gestion du raid**, créer, choisir tous les disques, lancer, laisser tourner ~600 minutes pour 4 x 3to.
1. Bug : impossible de se logguer en admin dans omv : `sudo omv-firstaid`. Reset les counters de fail log, reset le mdp
1. Créer le systeme de fichier sur le raid

## Solutions envisagées et rejetées
2. 	mdadm raid 5 ; ext4 fs ; 1 pool : zm/motion, data  
1.      pas de raid    
    * possible avec 3 disques durs seulement
    * ne demande pas config spéciale, seulement des [liens symboliques](http://forum.openmediavault.org/index.php/Thread/7529-How-to-share-your-data-across-Drives-with-symlinks-and-no-pooling/)
1.  ZFS & raid Z : 8go ram minimum. Avantages : pool, deduplication, snapshot
1. BTRFS (sorte de raid intégré directement) : compliqué, bcp moins de support car plus récent
1. ? demande souvent bcp  de ram

## recherche d'info
> I'm discovering NAS & OMV 3 as i'm setting up a HP proliant g1610t server.

> Currently most of my media files are on my main windows computer :
> 	windows : 4to normal drive for videos, formated NTFS. Half way full. Other drives won't move.
> 	Gen8 server : ssd for system, 1x 3to NAS drive (formated ext4). Both are almost empty.

> I'd like to buy other drives, 3 or 4tos and add them to the Gen8, restart setup if necessary.
> Ideally, I'd like to have :
> Gen8 : ssd for system, 3x 3to NAS drive, 1x 4to normal drive.

> On this server I'll run :
> OMV 3 + deluge, MotionEye (or ZoneMinder, but motioneye fits better with my raspberry pi cameras and doesn't require apache2), personal webserver (wordpress, display scripts for IoT stuff) and some backup solutions for my work.

> the disk usage would be :
> * media (movies, music) : 3 to - expanding...
> * data backup (work, pictures, misc, isos etc.) : 1 to
> * system backups : 1 to
> * motion (camera files) : 1 to
> * website : 1 gb


> I have a TON of questions, but mostly :

> * what kind of FS / raid / snapshot should I use ? 
> 	should i separate the motion files (a lot of writes) from the media/backup files (very few writes & reads)?
> * how do I safelly transfer my 3to of movies if I plan to reuse the same 4to drive in the final setup ? 
> 	Is it even possible whithout using another drive ?
> 	Can I : create a pool/raid/whatever, copy the media files, add the 4to drive to the pool ?


\####################################################################

ANSWER FROM DIEGO

> I'd go for ext4 filesystem over mdadm raid.

> mdadm allows creating "degraded" arrays, so you can build a raid 5 volume with just two drives (check "missing" parameter in mdadm man page), copy data from ntfs drive to it, and then wipe ntfs disk and then add it to the array . Later on you could add another drive to the array to expand it and then grow the ext4 filesystem in it.

> There's another option: ZFS. Pools, deduplication, snapshots... More complex for a begginer (IMHO) and quite RAM-hungry. 8 GB bare minimum and 16 GB recommended.

\########################################################################