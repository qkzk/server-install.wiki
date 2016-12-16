# Comment installer le SSD sur le port ODD et le rendre bootable ?

0. déplacer le ssd en haut, alimenter via l'alim du CDrom avec un adaptateur
1. formater une cle usb (SD formater) et copier dessus l'image de supergrub (win32sd truc)
2. booter avec la clé de supergrub
3. depuis supergrub, booter sur linux debian (show boot options)
4. [tuto omv forum](http://forum.openmediavault.org/index.php/Thread/5577-HP-Proliant-Servers/?postID=72582#post72582)  
> I discovered that my HP Microserver Gen8 does not boot from the 5th SATA port (the Optical Bay) when the controller is in AHCI mode. The server does boot from this drive if the controller is set to SATA Legacy mode (by changing the controller boot order for #2 to be first in sequence, ODD bays 1-4 are on controller #1, ODD port is on controller #2). I believe it can also boot from this port using the B120i RAID but regardless, I wanted to use AHCI mode.  
> This solution is not ideal, but it's a decent workaround. I wanted to boot Linux (Debian 7.4 with OpenMediaVault installed). I use a permanently connected USB with grub installed to boot the operating system installed on a 500gb 2.5" drive I installed in the top drive bay. 
> Remove all drives in the 4 main bays

				Install Linux, then from inside the new Linux installation:
			 	1. Zero the USB
				   dd if=/dev/zero of=/dev/sdc

				2. Create a 128 mb partion at the start of the USB
				   fdisk /dev/sdc 
				   ... use 'n' to create a partition
				   mkfs -t ext2 /dev/sdc1
				   mkdir /tmp/myusb
				   mount /dev/sdc1 /tmp/myusb
				   mkdir /tmp/myusb/boot

				3. Install grub to the USB, making sure the boot directory is on the USB drive: 
				   grub-install --boot-directory=/tmp/myusb/boot /dev/sdc

				3. Update the grub config, outputting to the USB.
				   update-grub --output=/tmp/myusb/boot/grub/grub.cfg

				4. Reboot the system and it should now boot grub from the usb (make sure the BIOS is configured for USB boot). The drives can now be reinstalled in to the main drive bays.

				Ca marche !