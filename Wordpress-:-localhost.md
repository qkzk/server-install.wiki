# Migrer Wordpress vers un localhost

## todo
* nom de domaine pour pouvoir y accéder depuis l'extérieur
* ouvrir à l'extérieur redirection des ports etc.
* version **live** : intégrer le site au serveur existant dans omv... pour l'instant il faut apache2 et omv, motioneye etc. tournent sur **ngnix**  
    1. localement
    1. ouvrir à l'extérieur
* backup auto du live, synchroniser (ouais ouais)

## Présentation

Migrer [Un site WP live](http://trucmuch.org) vers [le même site administré localement](192.168.x.x/truchmuch).

##Pré requis

_On sent déjà le talent de l'auteur_

**site live** 
* accès ftp, backup tout le site
* phpmyadmin, exporter la bdd wp

**localhost**
* debian jessie avec apache2 (todo : nginx)
* server ftp simple (vsftpd) 

### Un serveur ftp très simple : vsftpd
    # apt-get install vsftpd  
    # nano /etc/vsftpd.conf

changer :

    # Uncomment this to enable any form of FTP write command.  
    write_enable=YES

## Copier le site sur `localhost`

en ftp, créer un dossier dans l'home de l'user, copier le site, donner les droits à apache2

    sudo mv /home/user/site /var/www/site  
    sudo chown -R www-data /var/www/site

## Configurer Apache2
    # apt-get install wordpress curl apache2 mysql-server
Créer le mdp root de mysql

Créer le site

    # nano /etc/apache2/sites-available/wp.conf

Ajouter :

        Alias /wp/wp-content /var/lib/wordpress/wp-content
        Alias /wp /usr/share/wordpress
        <Directory /usr/share/wordpress>
            Options FollowSymLinks
            AllowOverride Limit Options FileInfo
            DirectoryIndex index.php
            Require all granted
        </Directory>
        <Directory /var/lib/wordpress/wp-content>
            Options FollowSymLinks
            Require all granted
        </Directory>

Activer le site

    # a2ensite wp

Relance apache2

    # service apache2 reload

Option ici : [keepalive](https://www.svennd.be/keepalive-on-or-off-apache-tuning/)

> _Edit the main Apache configuration file and turn off the KeepAlive setting:_

>     /etc/apache2/apache2.conf

>     KeepAlive Off

## MySQL



### Install MySQL

     sudo apt-get install mysql-server

 Input a secure password when prompted by the installation.

_à tester_

>  Run mysql_secure_installation to remove the test database and any extraneous user permissions added during the initial installation process:

>     sudo mysql_secure_installation
> It is recommended that you select yes (y) for all questions. If you already have a secure root password, you do not need to change it.

### Set Up a MySQL Database    
Next, you can create a database and grant your users permissions to use databases.

1. Log in to MySQL:

         # mysql -u root -p

1. Enter MySQL’s root password when prompted.
Create a database and grant your users permissions on it. Change the database name (`webdata`) and username (`username`). Change the password (`password`):

        create database webdata;    
        grant all on webdata.* to 'username' identified by 'password';    
        quit

## PHP

### Installer PHP

    # apt-get install php5 php-pear

### Logs

Create the log directory for PHP and give the Apache user ownership:

    sudo mkdir /var/log/php  
    sudo chown www-data /var/log/php  

If you need support for MySQL in PHP, then you must install the php5-mysql package:

    sudo apt-get install php5-mysql
    sudo systemctl restart apache2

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
## phpMyAdmin

### Installer phpMyAdmin

    sudo apt-get install phpmyadmin

choisir apache2 (à tester nginx), puis db-configcommon : yes

For each virtual host that you would like to give access to your PHPMyAdmin installation, create a symbolic link from the document root to the phpMyAdmin installation location (`/usr/share/phpmyadmin`):

    cd /var/www/html/example.org/public_html  
    sudo ln -s /usr/share/phpmyadmin

This will create a symbolic link named phpmyadmin in your document root.


### Securing phpMyAdmin
**.htaccess File**
Secure your phpMyAdmin directory using an `.htaccess` file that only allows specified IP addresses to access it. You can do this by creating an `.htaccess` file in your phpmyadmin directory. Substitute the proper paths and IP addresses for your particular configuration:

    nano /var/www/html/example.org/public_html/phpmyadmin/.htaccess

    order allow,deny  
    allow from 12.34.56.78

### Force SSL
You can force phpMyAdmin to use SSL in the phpMyAdmin configuration file `/etc/phpmyadmin/config.inc.php` by adding the following lines under the `Server(s) configuration` section:

    /etc/phpmyadmin/config.inc.php  
    $cfg['ForceSSL'] = 'true';

## Changer automatiquement les URL wordpress (certainement pas les locales définies comme un porc)

[tuto repris en entier](https://www.gregoirenoyelle.com/wordpress-migrer-site-script-interconnect-search-replace/)

Le script à déplacer [/it](https://interconnectit.com/products/search-and-replace-for-wordpress-databases/)

Penser à lui donner les droits `chown -R www-data /migrer `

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

