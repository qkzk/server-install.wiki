## Abandonné !
Remplacé par motioneye.

* motion eye utilise nginx comme omv
* motion eye est plus joli
* motion eye intègre mieux les caméras du raspberry
* motion eye a moins le style voulu... pour l'instant.

# 	ZoneMinder 1.29 

1. apt-get install mysql-server  
apt-get install apache2

2. [tuto install zoneminder](http://zoneminder.readthedocs.io/en/stable/installationguide/debian.html#easy-way-debian-jessie)  
commencer à step 3.

1. **rpicamera**  
add monitor  
** Config **  
remote  
** Source **  
hostname 192.168.0.xx  
port : xx81  
width : 768  
height : 1024  
cocher en bas pour l'url machin qui se transmet  
  
should work