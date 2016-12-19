# Installation d'Openmediavault 3.0 sur Debian Jessie

## Installation des sources d'omv 3.0

    # echo "deb http://packages.openmediavault.org/public erasmus main" > /etc/apt/sources.list.d/openmediavault.list  
    # apt-get update
apt-get update is working, but gives a warning:  

    W: GPG-Error: http://packages.openmediavault.org erasmus InRelease: The following signatures could not be verified because the public key is not available: NO_PUBKEY 7E7A6C592EF35D13  
   
You can solve this warning with: 
 
     # wget -O - http://packages.openmediavault.org/public/archive.key | apt-key add -  
before you do 
 
     # apt-get update  
      found: http://forums.openmediavault.org/index.php/Thread/10826-Guide-Howto-install-OpenMediaVault-on-Debian-8-x-Jessie-TESTING-EXPERIMENTAL/ 

## Installation des librairies et d'omv
     # apt-get install openmediavault-keyring postfix  # choisir `no config`
     # apt-get update  

Charger l'iso de Jessie (brancher la clé usb de debian jessie)
  
     # apt-get install openmediavault  

## L'erreur éventuelle peut provenir de la présence d'apache2  
    Errors were encountered while processing:  
    nginx-full  
    nginx  
    openmediavault  
**[virer complètement apache 2](https://github.com/qkzk/server-install/wiki/Linux-HowTo-and-Tips#d%C3%A9sinstaller-apache2)**

**l'installation est terminée**

## Initialisation d'omv 3.0
    omv-initsystem   
    reboot  
    omv-firstaid  
Accéder au serveur dans chrome : `hostname` 
login : `admin` 
pwd : `openmediavault`
enable ssh  