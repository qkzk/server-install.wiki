# QNAS reinstall

**problème** : QNAS tourne en debian8 et ça devient pénible. Par exemple : impossible d'installer Python 3.8 et donc de faire tourner HomeAssistant 

## Objectif

1. me passer d'OMV et installer le serveur complet moi même.
2. changer le DD pour mettre le vieil IBM 80go qui est toujours dans ma tour et ne sert plus.
3. pas devoir toucher aux fichiers mais virer tout ce que j'utilise pas vraiment

## Plan

1. backup @qnas:/home/quentin et /etc/
2. backup une liste des fichiers en particulier /media
3. préparer un backup de gdrive bien clean
2. nettoyer le 80 go, préparer une réinstall
3. tester une install dans une machine virtuelle avec tout le bordel
4. tester l'install en live après avoir retiré tous les disques
5. reinstaller les disques de stockage en espérant n'avoir rien perdu...

## Etat actuel

### disques

1. boot from usb avec super grub
2. optical bay (ssd 256go avec l'os dont /home)
3. lecteurs 3"5 : raid via OMV dans une pool

### Séquence de boot

1. boot from usb : super grub ---> boot vers optical disk
2. boot from optical disk

## Questions

1. quelle distro ?

   * arch / manjaro ------> rolling releases
   * debian ------> seul os supporté par OMV
   * centos ------> plus compliqué que debian (d'apres les fanbois)
   * ???
2. quels services sont nécessaires ?
   * nfs
   * urbackup
   * python, sqlite, mqtt
   * nginx
   * clamav
   * surveillance hardware @ omv
   * motionEye
3. Utiliser un max de trucs dans docker (emby et compagnie)
