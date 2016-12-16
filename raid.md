# raid ?!? 

## quelques infos sur les configs envisagées

1.	raid5 : 3 dd nécessaires ! même taille ? meme age etc. ?
2. 	zfs + raid zero : IMPOSSIBLE : bcp de ram
3.	raid10 : IMPOSSIBLE trop de doublons
1.	ou une seule pool sans raid : POSSIBLE
1.	ou btfs : COMPLIQUE


## Solutions retenues 
1.    -	mdadm raid 5 ; ext4 fs ; 10to = data (media, backup, perso mirror)  
     - disque 4to = zoneminder/motion,

2. 	mdadm raid 5 ; ext4 fs ; 1 pool : zm/motion, data  
1.      pas de raid    
    * possible avec 3 disques durs seulement
    * ne demande pas config spéciale, seulement des [liens symboliques](http://forum.openmediavault.org/index.php/Thread/7529-How-to-share-your-data-across-Drives-with-symlinks-and-no-pooling/)

## Installation (si le raid est retenu...)
**to do**