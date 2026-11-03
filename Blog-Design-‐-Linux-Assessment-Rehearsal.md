# Setup
* install apache, set up ip and domain, thats it
* Copy from other documentation

# USEFUL COMMANDS:
* Find Linux version: cat /etc/os-release 

# Installing PHP: 
* Run: sudo dnf -y install epel-release && dnf -y update
* Update PHP with: sudo dnf --refresh update 'php*'
* Restart PHP with: sudo systemctl restart php-fpm httpd
* Run: sudo dnf install https://rpms.remirepo.net/enterprise/remi-release-9.rpm
* Run: sudo dnf install -y dnf php84-php-fpm php84-php-intl php84-php-mbstring php84-php-apcu php84-php-curl php84-php-mysql php84-php-xml
* Enable PHP with: sudo systemctl enable --now php84-php-fpm.service

# Installing MariaDB:
* Run: sudo dnf install mariadb-server
* Run: sudo systemctl enable --now mariadb
* Run: sudo mysql_secure_installation
* Then: press enter when promted about root password, press n for unix_socket, press y to change root password, press y to remove anonymous user, press n for disabling root login, press y for remove test, press y for reload privileges 
* Log into MariaDB with: mysql -u root -p
* In the MariaDB console run: create database mediawiki;
* next: create user 'mediawiki'@'localhost' identified by 'nchauhan11';
* then: grant all privileges on mediawiki.* to 'mediawiki'@'localhost';
* and: MariaDB [(none)]> flush privileges;

# Installing MediaWiki:
* Exit the MariaDB console with ctrl + D
* run: sudo dnf install wget -y
* run: cd /var/www/
* run: sudo wget https://releases.wikimedia.org/mediawiki/1.38/mediawiki-1.38.0.zip
* run: sudo unzip mediawiki-1.38.0.zip
* run: sudo mv mediawiki-1.38.0/* html/
* run: sudo chown -R apache:apache /var/www/html
* run: sudo semanage fcontext -a -t httpd_sys_rw_content_t "/var/www/html(/.*)?"
* run: sudo restorecon -Rv /var/www/html
* run: sudo systemctl enable --now httpd

* [[ do the rest | https://docs.rockylinux.org/10/guides/cms/mediawiki/]]




