# Etablir le backup des raspberry

1. ajouter un share à omv
1. NFS avec les droits pour écrire en root
1. monter sur le raspberry (établir nfs ?)
1. installer rsnapshot
1. regler rsnapshot
1. tester 
1. fstab
1. rebooter, tester
1. regarder les tailles, les rangements

## OMV
## Raspberry

1. `sudo apt-get update`
1. `sudo apt-get install rsnapshot`
1. `sudo cp /etc/rsnapshot.conf /etc/rsnapshot.conf.default`
1. `sudo mkdir /media/backup_nas`
1. `sudo mount ipdunas:bckp_rpi /media/backup_nas`
1. `sudo mkdir /media/backup_nas/rpiX`
1. `sudo umount -a`
1. `sudo nano /etc/fstab`

    ajouter : 

    `ipdunas:bckp_rpi    /media/backup_nas   nfs    rsize=8192,wsize=8192,timeo=14,intr`
1. `sudo nano /etc/rsnapshot.conf`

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

1. `sudo rsnapshot configtest`
1. `sudo rsnapshot -t daily`
1. `sudo /etc/systemd/system/rsnapshot@.service`

        [Unit]
        Description=rsnapshot (%I) backup

        [Service]
        Type=oneshot
        Nice=19
        IOSchedulingClass=3
        ExecStart=/usr/bin/rsnapshot %I
1. `sudo /etc/systemd/system/rsnapshot-daily.timer`

        [Unit]
        Description=rsnapshot daily backup

        [Timer]
        # 14:30 is the clock time when to start it
        OnCalendar=14:30
        Persistent=true
        Unit=rsnapshot@daily.service

        [Install]
        WantedBy=timers.target
1. `systemctl enable rsnapshot-daily.timer`
1. `systemctl start rsnapshot-daily.timer`
1. `systemctl start rsnapshot@daily`



        







