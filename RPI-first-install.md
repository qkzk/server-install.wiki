## Next time

* tester si on peut ajouter wpa_supplicant.conf apres avoir flashé.  
* tester ssh idem cf plus bas
* tester bashrc

# SD Card

raspbian lite ou pixel selon l'usage
linux : flash sd card w/ ETCHER (verifier l'adresse /dev/sdf )

# SSH headless
For headless setup, SSH can be enabled by placing a file named ssh, without any extension, onto the boot partition of the SD card. When the Pi boots, it looks for the ssh file. If it is found, SSH is enabled, and the file is deleted. The content of the file does not matter: it could contain text, or nothing at all.

# First boot
Clavier, écran si pas de port rj45, sinon seulement l'alim

## sudo raspi-config
* password (attention au clavier qwerty)
* hostname
* localisation - SI un clavier : clavier (other, fr, fr)
* localisation - Timezone : Europe, Paris
* Interface (camera, ssh (enable), vnc, SPI, I2C etc.) selon l'usage
* advanced : expand filesystem
???
profit 

## wifi
    sudo nano /etc/wpa_supplicant/wpa_supplicant.conf  
network={
        ssid="yourssid"
        psk="yourssidpassword"
        key_mgmt=WPA-PSK
}

devrait s'updater auto, tester avec ifconfig wlan0 puis des pings locaux et internet

sinon `sudo wpa_cli reconfigure` puis reboot

## ntp
    sudo apt-get install ntpdate

## scripts

créer le script `ntp-refresh.sh`

ajouter :

    #! /usr/bin/env bash  
    sudo /etc/init.d/ntp stop  
    sudo ntpd -g -q  
    sudo /etc/init.d/ntp start  
    sudo /etc/init.d/ntp status  

puis

    sudo chmod 755 ntp-refresh.sh

## .bashrc

    nano .bashrc

### couleurs 
ajouter à la fin

    export PS1="\[\e]0;${debian_chroot:+($debian_chroot)}\u@\h: \w\a\]\[$(tput bold)\]\[\033[38;5;15m\]\[\033[48;5;9m\]\A$  

Rmq : `48;5;9m` = couleur de fond en rouge
Rmq : `38;5;15m` = couleur du texte en blanc

### alias


avec les autres alias, ajouter

        alias psg='ps -ef | grep python'  
        alias alheure='cd ~ && ./ntp-refresh.sh'  

## Vérifier le réseau local, donner un bail fixe si necessaire

## mises à jour :
    sudo apt-get update  
    sudo apt-get upgrade  
    sudo apt-get install git  


## Alias du desktop

ajouter un alias ssh vers le numero de la machine

## Hostname

    sudo nano /etc/hosts

ajouter le nom des machines, mettre à jour les autres machines avec le nom pour communiquer plus facilement

Et je pense que c'est tout...


    
    