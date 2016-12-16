# Fresh Install Debian

## Debian install

0. DL iso, copier sur une clé usb (renommer .iso en .img pour win32diskmachin).
1. defaire les autres disques durs que le ssd
2. booter sur la clé
3. pas de swap sur le ssd
4. langage UK, choisir TZ uk

## install complete, premier boot
6. **NTP**  
	`apt-get update`  
	`apt-get install ntp `  
  setup manuel de la TZ europe paris  
  rebooter si nécessaire
7. **SSH** 
to enable SSH login for a root user on Debian Linux system you need to first configure SSH server.  
 		nano /etc/ssh/sshd_config  
 			and change the following line:  
 				FROM:  
 				PermitRootLogin without-password  
 				TO:  
 				PermitRootLogin yes  
 			Once you made the above change restart your SSH server:  
 		/etc/init.d/ssh restart  
 				[ ok ] Restarting ssh (via systemctl): ssh.service.
1. ajouter l'utilisateur aux suoers
1. tester ssh

8. upgrade et installation de git  
`apt-get update`  
`apt-get upgrade`  
`apt-get install git`  
