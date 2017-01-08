# Comment changer les tailles des volumes logiques d'une partition ?

Durant l'installation de Debian (ou autre distro) il est courant d'opter pour des partitions logiques / et /home séparées. On peut aussi séparer / /home et /var /usr.  

Comment changer les tailles de ces partitions ?

En théorie tout peut-être fait sans rebooter, mais ce sera sans doute plus simple sur une clé usb live.

* `df -h`  affiche les partitions et leurs tailles  
* `parted` permet repartitionner le disque. Ici il ne peut rien faire car c'est un volume étendu qui occupe tout le disque et contient les partitions.  
* `etc/fstab` contient les informations de montage des partitions.

1. Rebooter sur un debian live
1. Repérer les disques et calculer les tailles nécessaires
1. suivre le how to ici : [resize logical volume](http://www.aboutlinux.info/2005/04/resizing-logical-volumes.html)
