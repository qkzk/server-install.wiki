# Migrer Wordpress vers un localhost tournant sous OMV 3.0 + plugin nginx & sql & phpmyadmin

## todo
* nom de domaine pour pouvoir y accéder depuis l'extérieur
* ouvrir à l'extérieur redirection des ports etc.
* backup auto du live, synchroniser (ouais ouais)

## Présentation

Migrer [Un site WP live](http://trucmuch.org) vers [le même site administré localement](192.168.x.x:customport).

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

> inutile
> ### Set Up a MySQL Database    
> Next, you can create a database and grant your users permissions to use databases.

> 1. Log in to MySQL:

>          # mysql -u root -p

> 1. Enter MySQL’s root password when prompted.
> Create a database and grant your users permissions on it. Change the database name (`webdata`) and username (`username`). Change the password (`password`):

>         create database webdata;    
>         grant all on webdata.* to 'username' identified by 'password';    
>         quit

> ## PHP

> ### Installer PHP

>     # apt-get install php5 php-pear

> ### Logs

> Create the log directory for PHP and give the Apache user ownership:

>     sudo mkdir /var/log/php  
>     sudo chown www-data /var/log/php  

> If you need support for MySQL in PHP, then you must install the php5-mysql package:

>     sudo apt-get install php5-mysql
>     sudo systemctl restart apache2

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
> ## phpMyAdmin

> ### Installer phpMyAdmin

>     sudo apt-get install phpmyadmin

> choisir apache2 (à tester nginx), puis db-configcommon : yes

> For each virtual host that you would like to give access to your PHPMyAdmin installation, create a symbolic link from the document root to the phpMyAdmin installation location (`/usr/share/phpmyadmin`):

>     cd /var/www/html/example.org/public_html  
>     sudo ln -s /usr/share/phpmyadmin

> This will create a symbolic link named phpmyadmin in your document root.


> ### Securing phpMyAdmin
> **.htaccess File**
> Secure your phpMyAdmin directory using an `.htaccess` file that only allows specified IP addresses to access it. You can do this by creating an `.htaccess` file in your phpmyadmin directory. Substitute the proper paths and IP addresses for your particular configuration:

>     nano /var/www/html/example.org/public_html/phpmyadmin/.htaccess

>     order allow,deny  
>     allow from 12.34.56.78

> ### Force SSL
> You can force phpMyAdmin to use SSL in the phpMyAdmin configuration file `/etc/phpmyadmin/config.inc.php` by adding the following lines under the `Server(s) configuration` section:

>     /etc/phpmyadmin/config.inc.php  
>     $cfg['ForceSSL'] = 'true';

> ## Changer automatiquement les URL wordpress (certainement pas les locales définies comme un porc)

> [tuto repris en entier](https://www.gregoirenoyelle.com/wordpress-migrer-site-script-interconnect-search-replace/)

> Le script à déplacer [/it](https://interconnectit.com/products/search-and-replace-for-wordpress-databases/)

> Penser à lui donner les droits `chown -R www-data /migrer `

> Semble inutile
> ## Changer les URL tapées à la main des trucs hébergés localement...

> Si certaines URL redirigent vers des hébergement locaux (par exemple fichiers trop gros pour l'upload classique de wordpress) il faut aussi rediriger les url

## Problème : tous les liens redirigent vers le site d'origine... 

En cas d’erreur
Contrôler l’URL qui a été remplacée

Directement dans la base de données (phpMyAdmin), il est possible de voir ce que l’on a mis à jour. L’URL principale du site se trouve dans la table d’options. Dans mon cas, elle s’appelle 1404gregoiretheme_options. Par défaut c’est wp_options. Tout dépends du préfixe que vous avez utilisez.

modifier : `siteurl` et `home`

Et là tout devrait marcher.

A tester néanmoins.

## Sources

* [wiki debian wordpress](https://wiki.debian.org/WordPress)
* [gregoirenoyelle](https://www.gregoirenoyelle.com/wordpress-migrer-son-site-local-vers-le-serveur-en-ligne/)  
* [Linode LAMP on Jessie](https://www.linode.com/docs/websites/lamp/lamp-on-debian-8-jessie/)  
* [Linode phpMyAdmin on Jessie](https://www.linode.com/docs/databases/mysql/install-and-configure-phpmyadmin-on-debian-8)  
* [InterConnectIt](https://interconnectit.com/products/search-and-replace-for-wordpress-databases/)  

