This installation guide is written for Debian 10 but probably works for other recent Debian distros as well.

## Dependencies

    apt install openjdk-11-jdk-headless mariadb-server nginx certbot python-certbot-nginx inotify-tools curl
    
## Users
    
    adduser --system --no-create-home climblive
    mkdir -p /opt/climblive /etc/climblive
    chown climblive /opt/climblive /etc/climblive
    
## Database
    
Create the database and an SQL user with the required permissions.    
    
    MariaDB [(none)]> CREATE DATABASE climblive;
    MariaDB [(none)]> USE climblive;
    MariaDB [climblive]> SOURCE scoreboard.sql
    MariaDB [climblive]> CREATE USER 'climblive'@'localhost' IDENTIFIED BY 'secretpassword';
    MariaDB [climblive]> GRANT ALL PRIVILEGES ON climblive.* TO 'climblive'@'localhost';
    
## Configuration
    
Add database config to `/etc/climblive/application.properties`.

````
jdbc.host = localhost
jdbc.port = 3306
jdbc.database = climblive 
jdbc.username = climblive 
jdbc.password = secretpassword
````

## Nginx

Download the nginx templates and enable the sites.
    
    wget https://raw.githubusercontent.com/climblive/scoreboard/develop/conf/nginx/sites-available/admin.climblive.app -P /etc/nginx/sites-available
    wget https://raw.githubusercontent.com/climblive/scoreboard/develop/conf/nginx/sites-available/api.climblive.app -P /etc/nginx/sites-available
    wget https://raw.githubusercontent.com/climblive/scoreboard/develop/conf/nginx/sites-available/climblive.app -P /etc/nginx/sites-available
    wget https://raw.githubusercontent.com/climblive/scoreboard/develop/conf/nginx/options-ssl.conf -P /etc/nginx
    wget https://raw.githubusercontent.com/climblive/scoreboard/develop/conf/nginx/snippets/gzip.conf -P /etc/nginx/snippets
    wget https://raw.githubusercontent.com/climblive/scoreboard/develop/conf/nginx/dhparam.pem -P /etc/nginx
    ln -s /etc/nginx/sites-available/climblive.app /etc/nginx/sites-enabled
    ln -s /etc/nginx/sites-available/*.climblive.app /etc/nginx/sites-enabled

## Let's Encrypt
    
Run certbot and choose to enable HTTPS for all sites. Choose to **not** create redirects since those are already in the templates.
    
    certbot --nginx --register-unsafely-without-email

## Systemd

Download the `climblive.service` systemd file into `/etc/systemd/system`.

    wget https://raw.githubusercontent.com/climblive/scoreboard/develop/conf/systemd/climblive.service -P /etc/systemd/system
    systemctl enable climblive
    systemctl start climblive
    
Check the status to make sure the service is up and running.

    systemctl status climblive

## Travis CI

In order for Travis CI to automatically deploy builds to the server we need to create a user for Travis and setup SSH key authentication.
    
    adduser --disabled-password travis
    sudo -utravis mkdir -p /home/travis/uploads /home/travis/.ssh
    sudo -utravis echo "ecdsa-sha2-nistp521 AAAAE2VjZHNhLXNoYTItbmlzdHA1MjEAAAAIbmlzdHA1MjEAAACFBAANNV4RiGEXlNlBYTTzjEMrsNNxS+Xx0ANtc5lRCSCHL2fmm+hGO4pImr2LiYd1dPdtxWF0z/Nrbsp7THHVaZQJhQDbdBhSD+ex1+IWrQr8ZTgYkvfq9/Kf3rxLwTXLbMnZA25vHQ+Wp1t/KVUCGqm4E16V5zL/aDsAXuYNGr0O5k3NdQ== travis" > /home/travis/.ssh/authorized_keys
    chown travis:travis /home/travis/.ssh/authorized_keys
    
Copy the `deployer.sh` script to `/root` and the `deployer.service` systemd file into `/etc/systemd/system`.

    wget https://raw.githubusercontent.com/climblive/scoreboard/develop/conf/deployer.sh -P /root
    chmod u+x /root/deployer.sh
    wget https://raw.githubusercontent.com/climblive/scoreboard/develop/conf/systemd/deployer.service -P /etc/systemd/system
    systemctl enable deployer
    systemctl start deployer
    
## Backups

Cron jobs for nightly database backups to Google Drive.

    0 5 * * * /bin/bash -c 'mysqldump --no-create-info --lock-tables=false scoreboard | bzip2 -c > /root/backups/climblive_`date +"\%Y\%m\%d_\%H\%M\%S"`.sql.bz2'
    0 6 * * * rclone sync /root/backups remote:backups