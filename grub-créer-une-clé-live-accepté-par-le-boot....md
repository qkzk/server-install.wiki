
* [superuser.com question](https://superuser.com/questions/1635672/how-can-i-create-an-automated-grub-rescue-disk-for-gen8-microservr)
* [superuser.com](https://unix.stackexchange.com/questions/604395/grub-randomly-stopped-working-modinfo-sh-doesnt-exist-proxy-stops-yum-install)

I DID IT

J'ai réussi à créer un clé bootable dont le NAS veut bien

1. Choisir une clé USB qui ne servira qu'à ça, s'assurer que le NAS est config
    pour booter dessus

2. Insérer la clé et repérer avec `sudo fdisk -l` où elle est

3. Installer quelques librairies pas présentes par défaut

```sh
# pour isntaller grub UEFI
sudo apt-get install grub-efi-amd64-bin
# pour avoir le fichier de MBR
sudo apt-get install syslinux-common
```


```sh
# crée un table GPT
sudo parted /dev/sdg --script mktable gpt
# crée une partition UEFI VFAT de 9MiB
sudo parted /dev/sdg --script mkpart EFI fat16 1MiB 10MiB
# la rend bootable, je crois
sudo parted /dev/sdg --script set 1 msftdata on
# créer un fs vfat
sudo mkfs.vfat -n EFI /dev/sdg1
# créer un dossier pour monter la clé
mkdir /tmp/usb-efi
sudo mount /dev/sdg1 /tmp/usb-efi
# grub install en mode EFI, sur la clé
sudo grub-install --no-uefi-secure-boot --removable --target=x86_64-efi --boot-directory=/tmp/usb-live/boot/ --efi-directory=/tmp/usb-efi /dev/sdg
# MAGIC copier le MBR GPT reconnu par le bios
sudo dd bs=440 count=1 conv=notrunc if=/usr/lib/syslinux/mbr/gptmbr.bin of=/dev/sdg
sudo umount /dev/sdg*
```
