# Maintenance du raid
## Réassemblage du raid suite à des erreurs

Voici le message que j'ai reçu, envoyé par un des scripts d'OMV


> This is an automatically generated mail message from mdadm
running on qnas
>
> A DegradedArray event had been detected on md device /dev/md0.
> Faithfully yours, etc.
>
> P.S. The /proc/mdstat file currently contains the following:
> Personalities : [raid6] [raid5] [raid4]
>
> md0 : active (auto-read-only) raid5 sda[0] sde[3] sdb[1]
>
>      8790405120 blocks super 1.2 level 5, 512k chunk, algorithm 2 [4/3] [UU_U]
>
>      bitmap: 21/22 pages [84KB], 65536KB chunk
>
> unused devices: <none>


Qu'est ce qu'il signifie ?

Grosso modo, que le disque `/dev/sdc` est sorti du raid5. Les données ne sont pas perdues pour autant mais il y a surement un problème.

**Qu'est ce que j'ai fait ?**

J'ai lu de la doc, en particulier ces posts :

* [degraded array event](https://www.saas-secure.com/online-services/degradedarray-event.html) : faut remplacer
* [degraded event](https://serverfault.com/questions/481774/degradedarray-event-on-dev-md1) : on peut rebuild
* [raid rebuild](https://forum.openmediavault.org/index.php/Thread/6367-RAID-5-Missing-need-help-for-rebuild/) : on peut parfois rebuild
* [degraded event on dev/md0](https://www.debian-fr.org/t/raid-1-degradedarray-event-on-dev-md-0/59080)

Ensuite j'ai tenté de voir ce qu'il était possible de voir sur les disques.

* le disque /dev/sdc est présent.
* d'après OMV (menus) il est présent, a des erreurs et n'est pas dans le raid
* impossible de le réajouter via les menus
* impossible de le re-add (`sudo mdadm --re-add /dev/md0 /dev/sdc`) parce que busy
* j'ai réussi à l'enlever du raid `sudo mdadm --remove /dev/md0 /dev/sdc` mais pas à le réajouter `sudo mdadm --add /dev/md0 /dev/sdc` ça m'affichait une erreur sur la taille
* d'après blockdev, ce disque avait une taille de 0

Donc, étant bloqué, j'ai commencé à chercher un remplacement (120€ :( )

et j'ai rebooté. 

## Reboot

Le serveur bip (le bios est lancé correctement et cherche à booter, ce qu'il refuse de faire car il y a des erreurs sur un des disques.

Et il n'avançait plus. Le routeur voyait bien la machine mais aucune réponse à ssh ou ping.

J'avais peur qu'il soit en train d'assembler tout seul (hautement improbable car j'avais viré le disque du raid mais sait-on jamais... et j'ai attendu le lendemain).

## Forcer le reboot

J'ai du brancher un clavier et un écran pour forcer le boot, il finit péniblement par booter et j'arrive sous debian.

## Réassemblage

Cette fois, ça fonctionne mieux :

~~~bash
$ sudo blockdev --report /dev/sdc
RO    RA   SSZ   BSZ   StartSec            Size   Device
rw   256   512  4096          0   3000592982016   /dev/sdc
$ sudo blockdev --report /dev/sda
RO    RA   SSZ   BSZ   StartSec            Size   Device
rw   256   512  4096          0   3000592982016   /dev/sda
~~~

J'ai tenté de réassembler

~~~
$ sudo mdadm --add /dev/md0 /dev/sdc
~~~

Et pour l'instant ça assemble, très lentement...
~~~

## Quelques logs pour info

~~~bash
$ cat /proc/mdstat
Personalities : [raid6] [raid5] [raid4] 
md0 : active raid5 sdc[2] sda[0] sde[3] sdb[1]
      8790405120 blocks super 1.2 level 5, 512k chunk, algorithm 2 [4/3] [UU_U]
      [>....................]  recovery =  2.1% (63622784/2930135040) finish=44880.4min speed=1064K/sec
      bitmap: 21/22 pages [84KB], 65536KB chunk

unused devices: <none>
~~~

## Étapes suivantes

1. laisser l'assemblage et prier pour que rien d'autre ne soit corrompu, bref que ça termine bien
2. remplacer le disque 100/120€ selon les vendeurs, pas un super prix pour un disque qui a 3 ans +. Tout renouvelever va durer 1000 ans et coûter un bras, pas envisageable
3. Pour le remplacer : `mdadm --remove ...`, démonter (pas se tromper wtf), remonter, `mdadm --add ...`, ???

## Et c'est un fail :

~~~bash
20:26 quentin@qnas ~ $ cat /proc/mdstat
Personalities : [raid6] [raid5] [raid4] 
md0 : active raid5 sdc[2](F) sda[0] sde[3] sdb[1]
      8790405120 blocks super 1.2 level 5, 512k chunk, algorithm 2 [4/3] [UU_U]
      bitmap: 20/22 pages [80KB], 65536KB chunk
~~~

On est revenu à la case départ... 

* Je vais donc racheter un disque dur
* j'ai acheté un disque dur, le même que les autres, à 99€ sur cdiscount. Bonne idée ? pas sûr.

## Installer un nouveau disque.

1. enlever de la config du raid avec `mdadm --remove /dev/md0 /dev/sdc`
2. enlever le disque physique, monter le nouveau
3. vérifier qu'il est bien dans `/dev/sdc`
3. ajouter avec `mdadm --add /dev/md0 /dev/sdc`
4. ???

### En détail

1. vérifier qui est qui avant de démonter...

~~~bash
   mdadm --detail-platform
~~~

~~~
 Platform : Intel(R) Matrix Storage Manager
         Version : 8.9.0.1023
     RAID Levels : raid0 raid1 raid10 raid5
     Chunk Sizes : 4k 8k 16k 32k 64k 128k
       Max Disks : 6
     Max Volumes : 2
  I/O Controller : /sys/devices/pci0000:00/0000:00:1f.2
           Port0 : /dev/sda (3MT0585Z)
           Port1 : - non-disk device (ATAPI DVD D  DH16D4S) -
           Port2 : /dev/sdb (WD-WCANK2850263)
           Port3 : /dev/sdc (3MT005ML)
           Port4 : /dev/sdd (WD-WCANK2850441)
           Port5 : /dev/sde (WD-WCANK2852905)
           Port6 : - no device attached –
~~~

* je pense avoir étiqueté quelque chose en 2016 mais est-ce bien certain ?
* tant qu'on ne change pas le contrôleur sata, `/dev/sda` reste le premier etc.
* état actuel`mdadm --detail --scan`
* ancienne config  dans `/etc/mdadm.conf` ou `/etc/mdadm/mdadm.conf`

2. revoir le montage physique, essayer de pas péter les clips plastique

* [démontage complet anand tech](https://www.youtube.com/watch?v=-nWmb2GdqHc), on voit tout
* [ajouter des disques, autre vue](https://www.youtube.com/watch?v=dJ2jyFBY-C8) moins complet

3. Qui est qui ?

~~~bash
$ sudo smartctl /dev/sda
smartctl 6.4 2014-10-07 r4002 [x86_64-linux-3.16.0-4-amd64] (local build)
Copyright (C) 2002-14, Bruce Allen, Christian Franke, www.smartmontools.org

=== START OF INFORMATION SECTION ===
Model Family:     Western Digital Red
Device Model:     WDC WD30EFRX-68EUZN0
Serial Number:    WD-WCC4N3LHTSCZ
LU WWN Device Id: 5 0014ee 2b87b6f7c
Firmware Version: 82.00A82
User Capacity:    3,000,592,982,016 bytes [3.00 TB]
Sector Sizes:     512 bytes logical, 4096 bytes physical
Rotation Rate:    5400 rpm
Device is:        In smartctl database [for details use: -P show]
ATA Version is:   ACS-2 (minor revision not indicated)
SATA Version is:  SATA 3.0, 6.0 Gb/s (current: 6.0 Gb/s)
Local Time is:    Tue Jan 28 18:40:39 2020 CET
SMART support is: Available - device has SMART capability.
SMART support is: Enabled

$ sudo smartctl /dev/sdb
=== START OF INFORMATION SECTION ===
Model Family:     Western Digital Red
Device Model:     WDC WD30EFRX-68EUZN0
Serial Number:    WD-WCC4N3LHT3D8
LU WWN Device Id: 5 0014ee 26325d416
Firmware Version: 82.00A82
User Capacity:    3,000,592,982,016 bytes [3.00 TB]
Sector Sizes:     512 bytes logical, 4096 bytes physical
Rotation Rate:    5400 rpm
Device is:        In smartctl database [for details use: -P show]
ATA Version is:   ACS-2 (minor revision not indicated)
SATA Version is:  SATA 3.0, 6.0 Gb/s (current: 6.0 Gb/s)
Local Time is:    Tue Jan 28 18:41:05 2020 CET
SMART support is: Available - device has SMART capability.
SMART support is: Enabled

$ sudo smartctl /dev/sdc
smartctl 6.4 2014-10-07 r4002 [x86_64-linux-3.16.0-4-amd64] (local build)
Copyright (C) 2002-14, Bruce Allen, Christian Franke, www.smartmontools.org

=== START OF INFORMATION SECTION ===
Model Family:     Western Digital Red
Device Model:     WDC WD30EFRX-68EUZN0
Serial Number:    WD-WCC4N3HS6VK6
LU WWN Device Id: 5 0014ee 20dd09e6b
Firmware Version: 82.00A82
User Capacity:    3,000,592,982,016 bytes [3.00 TB]
Sector Sizes:     512 bytes logical, 4096 bytes physical
Rotation Rate:    5400 rpm
Device is:        In smartctl database [for details use: -P show]
ATA Version is:   ACS-2 (minor revision not indicated)
SATA Version is:  SATA 3.0, 6.0 Gb/s (current: 3.0 Gb/s)
Local Time is:    Tue Jan 28 18:39:31 2020 CET
SMART support is: Available - device has SMART capability.
SMART support is: Enabled

$ sudo smartctl /dev/sdd
=== START OF INFORMATION SECTION ===
Model Family:     Western Digital Red
Device Model:     WDC WD30EFRX-68EUZN0
Serial Number:    WD-WCC4N0FVSTDL
LU WWN Device Id: 5 0014ee 2b7f303fe
Firmware Version: 82.00A82
User Capacity:    3,000,592,982,016 bytes [3.00 TB]
Sector Sizes:     512 bytes logical, 4096 bytes physical
Rotation Rate:    5400 rpm
Device is:        In smartctl database [for details use: -P show]
ATA Version is:   ACS-2 (minor revision not indicated)
SATA Version is:  SATA 3.0, 6.0 Gb/s (current: 3.0 Gb/s)
Local Time is:    Tue Jan 28 18:41:30 2020 CET
SMART support is: Available - device has SMART capability.
SMART support is: Enabled
~~~

**En comparant les numéros de série j'ai eu confirmation :  c'est bien le 3eme disque qui est foireux et je l'ai démonté**

Selon la configuration du raid il faut parfois formater le disque. Chez moi c'est inutile.

[formater un disque pour raid5](http://www.tjansson.dk/2013/12/replacing-a-failed-disk-in-a-mdadm-raid/)

~~~bash
# parted -a optimal /dev/sde 
(parted) mklabel gpt
(parted) mkpart primary 1 -1
(parted) set 1 raid on                                                    
(parted) print                                                                
Model: ATA WDC WD30EFRX-68E (scsi)
Disk /dev/sde: 3001GB
Sector size (logical/physical): 512B/4096B
Partition Table: gpt
 
Number  Start   End     Size    File system  Name     Flags
 1      1049kB  3001GB  3001GB               primary  raid
 
(parted) quit                                                             
Information: You may need to update /etc/fstab.
~~~

## Étape suivante

Remonter le disque, rebooter (il cherche encore l'ancien, il me semble)


Vérifier le numéro de série avec 

~~~
$ sudo smartctl --all /etc/sdc
~~~


Et simplement l'ajouter au raid avec :

~~~bash
$ sudo mdadm --add /etc/md0 /etc/sdc
/etc/sdc added to the raid # ou message du genre
~~~

Le raid l'ajoute immédiatement et commence sa reconstruction

Suivre l'avancée :

~~~
cat /proc/mdadm
~~~

## Premier bilan

18h de réassemblage

~~~
$ cat /proc/mdstat
Personalities : [raid6] [raid5] [raid4] 
md0 : active raid5 sdc[4] sda[0] sdd[3] sdb[1]
      8790405120 blocks super 1.2 level 5, 512k chunk, algorithm 2 [4/4] [UUUU]
      bitmap: 2/22 pages [8KB], 65536KB chunk

unused devices: <none>
~~~

### diagnostics

* selftest court (2 mins)

   ~~~bash
   sudo smartctl -t short /dev/sda
   ~~~

* selftest long (2 heures)

   ~~~bash
   sudo smartctl -t long /dev/sda
   ~~~

* résultats

   ~~~bash
   smartctl -l selftest /dev/sda
   ~~~

* bilan : aucune erreur détectée sur les 4 disques par le test court
  
  Je ferai des tests longs une fois le NAS remis en place