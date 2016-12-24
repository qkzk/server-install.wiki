# Todo :

** backup d'omv ailleurs...**

# Backup des raspberry sur le nas

Crée un share commun à tous les raspberry avec les backups des différents dossiers nécessaires.
L'accès se fait via NFS et tous les raspberry écrivent au même endroit. Sans doute bof niveau sécu...
Le backup se fait en PUSH (pas idéal niveau sécu tjrs) via NFS (le serveur doit être booté quand les raspi se lancent, là aussi c'est bof).
Tous les jours, à une certaine heure, les raspi vont lancer leur backup différentiels.

## OMV

1. Créer un share : `path : data/bckp_rpi/` - si ça merde créer d'abord le dossier au bon endroit ( `/media/trucmuche/data/bckp_rpi` )  
1. privileges : R+W pour l'user principal
1. ACL : R+W pour l'user principal, ajouter root et sudo (?)
1. NFS, enable, ajouter le share, privileges : `subtree_check,secure,no_root_squash` pour autoriser root à écrire dessus

## Raspberry

1. `sudo apt-get update`
1. `sudo apt-get install rsnapshot`
1. `sudo cp /etc/rsnapshot.conf /etc/rsnapshot.conf.default` pour garder la config par défaut
1. `sudo mkdir /media/backup_nas` crée le point de montage
1. `sudo mount ipdunas:bckp_rpi /media/backup_nas` monte le share en NFS
1. `sudo mkdir /media/backup_nas/rpiX` pour créer le dossier de sauvegarde et tester l'écriture
1. `sudo umount -a` On va monter automatiquement via fstab
1. `sudo nano /etc/fstab`

    ajouter : 

    `ipdunas:bckp_rpi    /media/backup_nas   nfs    rsize=8192,wsize=8192,timeo=14,intr`
1. `sudo nano /etc/rsnapshot.conf`  
    **attention les éléments sont séparés par des TAB, pas des espaces !**  
    sauvegarde tous les jours, l'horaire sera spécifié. Crée 7 sauvegardes, pendant 4 semaines. Et il roll dessus.

        ###########################
        # SNAPSHOT ROOT DIRECTORY #
        ###########################
         
        #snapshot_root  /var/cache/rsnapshot/  
        snapshot_root   /media/backup_nas/rpiX/

        ...

        # Uncomment this to specify the path to rsnapshot-diff.
        #
        cmd_rsnapshot_diff      /usr/bin/rsnapshot-diff

        ...

        #########################################
        #           BACKUP INTERVALS            #
        # Must be unique and in ascending order #
        # i.e. hourly, daily, weekly, etc.      #
        #########################################

        #retain         hourly  6
        retain          daily   7
        retain          weekly  4
        #retain monthly 3

        ...

        ###############################
        ### BACKUP POINTS / SCRIPTS ###
        ###############################

        # LOCALHOST
        backup  /home/          rpi1/
        backup  /etc/           rpi1/
        backup  /usr/local/     rpi1/

1. `sudo rsnapshot configtest` test de la syntaxe
1. `sudo rsnapshot -t daily` preview des actions
1. `sudo nano /etc/systemd/system/rsnapshot@.service` pour créer le fichier de service

        [Unit]
        Description=rsnapshot (%I) backup

        [Service]
        Type=oneshot
        Nice=19
        IOSchedulingClass=3
        ExecStart=/usr/bin/rsnapshot %I
1. `sudo nano /etc/systemd/system/rsnapshot-daily.timer` et son timer

        [Unit]
        Description=rsnapshot daily backup

        [Timer]
        # 14:30 is the clock time when to start it
        OnCalendar=14:30
        Persistent=true
        Unit=rsnapshot@daily.service

        [Install]
        WantedBy=timers.target
1. `sudo systemctl enable rsnapshot-daily.timer` l'ajouter aux services
1. `sudo systemctl start rsnapshot-daily.timer` le lancer
1. `sudo systemctl start rsnapshot@daily` lancement manuel, il devrait se lancer à l'heure spécifiée.

## Sources

### Utilisées :
* [Arch Linux Wiki : rsnapshot](https://wiki.archlinux.org/index.php/Rsnapshot)
* [Linux Config : rsnapshot](https://linuxconfig.org/guide-to-rsnapshot-and-incremental-backups-on-linux)
* [redhat : mounting NFS share](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/3/html/System_Administration_Guide/s1-nfs-mount.html)

### A explorer :
[SE : backup a rpi](http://raspberrypi.stackexchange.com/questions/37842/backup-raspberry-pi-automatically-with-incremental-backups)  
en particulier :
**23.2.2. Mounting NFS File Systems using autofs**  
[SE : Can a rpi be used to create a backup of itself ?](http://raspberrypi.stackexchange.com/questions/5427/can-a-raspberry-pi-be-used-to-create-a-backup-of-itself/28087#28087)


        







