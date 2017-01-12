# Tips

## screen
**General Information**

If you want to run a command, process or whatever via SSH directly and move it to the background attach to it later again, screen is what you need.

**Installation**

`# apt-get install screen`

**Usage**

Start screen with command   
`$ screen`  
Inside that screen, start your process like you allways do. You detach from that screen with `CTRL+A` then hit `D`.  

The screen now runs in the background, you can even drop off your SSH connection. 

Once you reconnect via SSH and want to reconnect to your screen, simply type in `screen -r` If there's more then one intance of screen running, you will get notified that there are multiple instances running and you need to specificy which instance you want to resume. You can also pull up that list by typing in `screen -list`. You can resume the screen you want by typing `screen -r <id_from_list>`.


## Un serveur ftp très simple : **vsftpd**

**Inutile dans OMV qui en contient déjà un**
    # apt-get install vsftpd  
    # nano /etc/vsftpd.conf

changer :

    # Uncomment this to enable any form of FTP write command.  
    write_enable=YES

## désinstaller apache2
Follow these steps to remove the apache2 service using Terminal:

First stop the apache2 service if it is running with: `sudo service apache2 stop`
Now remove and cleanup all the apache2 packages with:
`sudo apt-get purge apache2 apache2-utils apache2.2-bin apache2-common`
Finally, run `sudo apt-get autoremove` just in case any other cleanup in needed
You can do the following two tests to confirm apache has been removed:

`which apache2` - should return a blank line
`sudo service apache2 start` - should return apache2: unrecognized service


## lancer des process au boot ou à intervalle régulier avec crontab
[source](https://help.ubuntu.com/community/CronHowto)

## VNC : remote desktop
* `$ sudo apt-get install tightvncserver`
* [autostart vnc](http://askubuntu.com/questions/120973/how-do-i-start-vnc-server-on-boot)

## ssmtp & mail : envoyer des mails depuis la console
**à déplacer : OMV le fait automatiquement, c'est une config desktop**
* [install ssmtp](https://www.cyberciti.biz/tips/linux-use-gmail-as-a-smarthost.html) - utiliser un application password du compte google
* `echo "message body : this is a test" | mail -s "Object" username@gmail.com`

## clamav : linux antivirus
**A déplacer : OMV le fait automatiquement et c'est une config pour le desktop**
* [configurer clamav](https://www.howtoforge.com/tutorial/configure-clamav-to-scan-and-notify-virus-and-malware/)
* editer le mail selon le format proposé plus haut pour le client par defaut de debian -- attention il ne semble pas gérer les fichiers attachés, il faut `cat`
* [manuel clamav](https://github.com/vrtadmin/clamav-faq/blob/master/manual/clamdoc.pdf)
