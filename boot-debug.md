# Impossible de booter ?

## si problème partitions :

1. booter sur le live usb de GParted (Gnome Partition Edition)
2. changer, appliquer
3. monter le disque systeme, editer /etc/fstab en ajoutant les descriptifs à la main
4. une fois booté, changer les descriptifs selon les infos uuid

## si le serveur refuse de booter sur le ssd
1. booter sur supergrub
2. choisir la partition linux
3. reinstaller grub sur une clé usb
4. defaire le supergrub et rebooter