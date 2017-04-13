# Migrer un Wordpress Existant sur un Raspberry Pi

## NGINX
installation classique 
`sudo apt-get install nginx`
Tester le server
`sudo /etc/init.d/nginx start`

> http://ip.du.rpi

## PHP5
installation classique
`sudo apt-get install php5-fpm`

## Enable PHP5 in NGINX
`sudo nano etc/nginx/sites-enabled/default`

editer : `index index.html index.htm;`
vers : `index index.php index.html index.htm;`

Scroll down until you find a section with the following content:

    # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
    #
    # location ~ \.php$ {

Edit by removing the # characters on the following lines:

location ~ \.php$ {
    include snippets/fastcgi-php.conf;
    fastcgi_pass unix:/var/run/php5-fpm.sock;
}
It should look like this:

            # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
            #
            location ~ \.php$ {
                    include snippets/fastcgi-php.conf;
     
                    # With php5-cgi alone:
            #       fastcgi_pass 127.0.0.1:9000;
                    # With php5-fpm:
                    fastcgi_pass unix:/var/run/php5-fpm.sock;
            }
Reload the configuration file

    sudo /etc/init.d/nginx reload
## Test PHP

Open `index.php` with a text editor:

    sudo nano index.php
Add some dynamic PHP content by replacing the current content:

    <?php echo phpinfo(); ?>

## mysql
    sudo apt-get install mysql-server

### Set Up a MySQL Database    
Next, you can create a database and grant your users permissions to use databases.

1. Log in to MySQL:

         # mysql -u root -p

1. Enter MySQL’s root password when prompted.
Create a database and grant your users permissions on it. Change the database name (`webdata`) and username (`username`). Change the password (`password`):

        create database webdata;    
        grant all on webdata.* to 'username' identified by 'password';    
        quit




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

## Edit NGINX defaut config file

ajouter

    location /phpmyadmin {    
                   root /usr/share/;    
                   index index.php index.html index.htm;    
                   location ~ ^/phpmyadmin/(.+\.php)$ {    
                           try_files $uri =404;    
                           root /usr/share/;    
                           # fastcgi_pass 127.0.0.1:9000;    
                           fastcgi_pass unix:/var/run/php5-fpm.sock;    
                           fastcgi_index index.php;
                           fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
                           include /etc/nginx/fastcgi_params;
                   }
                   location ~* ^/phpmyadmin/(.+\.(jpg|jpeg|gif|css|png|js|ico|html|xml|txt))$ {
                           root /usr/share/;
                   }
            }
            location /phpMyAdmin {
                   rewrite ^/* /phpmyadmin last;
            }

## relancer le site, copier le site, tester phpmyadmin


## Modifier les liens cf tuto
[it](https://www.gregoirenoyelle.com/wordpress-migrer-site-script-interconnect-search-replace/)

[tuto](https://www.gregoirenoyelle.com/wordpress-migrer-site-script-interconnect-search-replace/)


## sources
[how to rpi](https://howtoraspberrypi.com/install-nginx-raspbian-and-accelerate-your-raspberry-web-server/)  
[rpi](https://www.raspberrypi.org/documentation/remote-access/web-server/nginx.md)  
[kevin truc](https://kevindekoninck.com/raspberry-pi-install-nginx-mysql-php/)  
[phpmyadmin : bad gateway](https://askubuntu.com/questions/207957/php-fpm-nginx-phpmyadmin-502-bad-gateway)  
