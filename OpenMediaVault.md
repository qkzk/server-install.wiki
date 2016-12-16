# openmediavault ########### MOINS d'etapes car pas ZONEMINDER #########

## Install OpenMediaVault on Debian Jessie

echo "deb http://packages.openmediavault.org/public erasmus main" > /etc/apt/sources.list.d/openmediavault.list  
apt-get update  
\# apt-get update is working, but gives a warning:  
\# W: GPG-Error: http://packages.openmediavault.org erasmus InRelease: The following signatures could not be verified because the public key is not available: NO_PUBKEY 7E7A6C592EF35D13  
   
\# You can solve this warning with:  
wget -O - http://packages.openmediavault.org/public/archive.key | apt-key add -  
\# before you do  
apt-get update  
\# found: http://forums.openmediavault.org/index.php/Thread/10826-Guide-Howto-install-OpenMediaVault-on-Debian-8-x-Jessie-TESTING-EXPERIMENTAL/ 
apt-get install openmediavault-keyring postfix
apt-get update  
\# charger l'iso de Jessie (brancher la clé usb de debian jessie)  
apt-get install openmediavault <-------------------------- ERROR ****  
\# ERROR ***  
Errors were encountered while processing:  
nginx-full  
nginx  
openmediavault  
\# apache2 empeche nginx de se lancer !  on le desactive  
\# ERROR *** FIN   
sudo systemd stop apache2 \#pour le désactiver  
apt-get remove --purge apache2 \#pour le virer  
\# l'installation se poursuit !  
omv-initsystem   
reboot  
omv-firstaid  
\#chrome : hostname (admin, openmediavault) - enable sshchrome : hostname (admin, openmediavault) - enable ssh  