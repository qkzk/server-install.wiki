# Migrer Wordpress vers un localhost tournant sous OMV 3.0 + plugin nginx & sql & phpmyadmin

## todo
* nom de domaine pour pouvoir y accéder depuis l'extérieur
* ouvrir à l'extérieur redirection des ports etc.
* backup auto du live, synchroniser (ouais ouais)
* tester adresse par nom

## Présentation

Migrer Un site WP live (http://trucmuch.org) vers le même site hébergé localement (http://192.168.x.x:customport).

##Pré requis

_On sent déjà le talent de l'auteur_

**site live** 
* accès ftp, backup tout le site
* phpmyadmin, exporter la bdd wp

**localhost**
* debian jessie avec omv 3.0
* ssh (on s'en doutait)

## Copier le site sur `localhost`

créer un share, l'ajouter à smb.
privileges : ajouter les users, +rw
acl : 
* propriétaire : www-data
* groupe : users
* autres : +rw
* recursif

Copier le site à la racine du share en question

    sudo mv /home/user/site /var/www/site  
    sudo chown -R www-data /var/www/site

## Installer le plugin d'OMV extras (cf installation omv extras) : nginx
options : 

**serveur**
* répertoire : le share
* utiliser root : cocher
* repertoire public : décocher
* type d'hôte : port (** todo : tester adresse**)
* port : autre chose que 80 (** todo : adresse !**)
* ssl : décocher (** todo... **)
* php : cocher
* pool php-fpm : celle crée ici
* défaut : cocher
* utiliser index : cocher
* utiliser index.html & index.php
* htacces : décocher
* journalisation : cocher


**pool**
* utilisateur : www-data
* groupe : www-data
* erreurs : on
* erreurs html : on
* le reste par défaut.

## MySQL



### Install MySQL via le plugin OMV Extras

general settings
* activer
* mise en réseau
* adresse liée : 127.0.0.1
* sql management site

Réinitialiser le mdp pour le root

sauvegarder, relancer.

mysql : show.

## MyWebSQL

créer une table `wordpress`

y accéder et importer la table.

changer l'adresse locale

tester 


### Diriger correctement le site

Une fois ces éléments obtenus vous allez modifier le fichier `wp-config.php` à la racine de votre site en insérant les éléments vus précédemment. Vous aurez à nouveau besoin de vous connecter en FTP en utilisant un éditeur de texte.

    // ** Réglages MySQL - Votre hébergeur doit vous fournir ces informations. ** //  
    /** Nom de la base de données de WordPress. */  
    define('DB_NAME', 'labdd');  

    /** Utilisateur de la base de données MySQL. */  
    define('DB_USER', 'root');  

    /** Mot de passe de la base de données MySQL. */  
    define('DB_PASSWORD', 'password-root-sql');  

    /** Adresse de l'hébergement MySQL. */  
    define('DB_HOST', 'localhost');  

_Attention chez **free** ces infos sont différentes, à tester, cf fichiers récupérés_

## Changer automatiquement les URL wordpress 

### Avec le script Search and Replace Database
[tuto repris en entier](https://www.gregoirenoyelle.com/wordpress-migrer-site-script-interconnect-search-replace/)

Le script à déplacer [/it](https://interconnectit.com/products/search-and-replace-for-wordpress-databases/)  
Penser à lui donner les droits `chown -R www-data /migrer `

### Directement dans la BDD
1. Ouvrir le fichier `.sql` dans sublime text (l'éditeur le plus rapide avec des gros fichiers)  
1. CTRL + H : remplacer `http://anciene.adresse` par `http://nouvelle.adresse`  
1. compresser le fichier en .zip et l'importer dans phpMyAdmin.

## Problème : tous les liens redirigent vers le site d'origine... 

En cas d’erreur
Contrôler l’URL qui a été remplacée

Directement dans la base de données (phpMyAdmin), il est possible de voir ce que l’on a mis à jour. L’URL principale du site se trouve dans la table d’options. Dans mon cas, elle s’appelle 1404gregoiretheme_options. Par défaut c’est wp_options. Tout dépends du préfixe que vous avez utilisez.

modifier : `siteurl` et `home`

Et là tout devrait marcher.

A tester néanmoins.

## bad gateway (nginx)


When you will find 502 Bad Gateway error
* Nginx running as proxy for Apache web server.
* Nginx running with PHP-FPM daemon.
* Nginx running with other services as gateway.
* Bad buffering/timeout configuration.

Before getting deep into all of this options, you must understand what does the 502 Bad Gateway error message mean. So, the error is an HTTP Status Code error and it’s happening at the gateway. What the hell is a gateway? In simple words, a gateway, is like an access point, a bridge that communicate one service with another, in this case the gateway can be a service/application that is working and receiving requests from Nginx web server.

**Nginx with PHP-FPM:** same as Apache example, let’s imagine your php daemon stop working, or get’s overloaded by requests, it will not work properly and the all the php requests from nginx would not be served, so, a 502 Bad Gateway error will appear. How to fix it? Restart php-fpm daemon and check the logs.


### Solution perso

php-fpm ne prenait pas en compte la pool crée pour qkzk. Donc il ne le loadait pas. Trouvé en comparant `sudo systemctl status php5-fpm.service`

1. vérifier les settings dans omv (nginx, server, pools). forcer une réécriture et relancer le server depuis omv
1. relancer `sudo systemctl restart php5-fpm.service` et check à nouveau. On doit voir la pool (avec l'uid du disque en question) dans la liste.
1. ???
1. profit

### Spécial pour une migration chez free.fr
1. vider la bdd
1. éditer les liens du fichier sql (http://trucmuche.free.fr)
1. tenter de l'uploader. Si elle est refusée pour l'encodage utf8bmtruc : modifier l17:  

    /*!40101 SET NAMES utf8 */;
1. uploader la bdd, ça devrait passer
1. uploader les fichiers sur le ftp
1. ajouter htaccess  

    &lt;IfDefine Free&gt;  
    php56 1  
    &lt;/IfDefine&gt;  
1. éditer wp-config.php et uploader 

## Sources

* [wiki debian wordpress](https://wiki.debian.org/WordPress)
* [gregoirenoyelle](https://www.gregoirenoyelle.com/wordpress-migrer-son-site-local-vers-le-serveur-en-ligne/)  
* [Linode LAMP on Jessie](https://www.linode.com/docs/websites/lamp/lamp-on-debian-8-jessie/)  
* [Linode phpMyAdmin on Jessie](https://www.linode.com/docs/databases/mysql/install-and-configure-phpmyadmin-on-debian-8)  
* [InterConnectIt](https://interconnectit.com/products/search-and-replace-for-wordpress-databases/)  
* [Scalescale : tips / nginx](https://www.scalescale.com/tips/nginx/502-bad-gateway-error-using-nginx/) : bad gateway...
