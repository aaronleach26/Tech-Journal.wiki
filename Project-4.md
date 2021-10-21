# Web Application and Database Redundancy

## Installing MySQL
* Install MySQL server  
`sudo apt install mysql-server`
* Configure MySQL securely  
`sudo mysql_secure_installation`
* Repeat on the other servers

### Setting up Replication
* Log into MySQL  
`sudo mysql -u root -p`
* Generate UUID - Format should be "00000000-1111-2222-3333-444444444444"  
`SELECT UUID();`
* Record UUID, it is needed later
* Exit MySQL

* Edit /etc/mysql/my.cnf file  
`sudo vim /etc/mysql/my.cnf`
* Add to end of file  
```
[mysqld]

server_id=1 
bind-address=0.0.0.0
gtid_mode=ON 
enforce_gtid_consistency=ON
binlog_checksum=NONE

plugin_load_add='group_replication.so'
group_replication_single_primary_mode=OFF
loose-group_replication_group_name="00000000-1111-2222-3333-444444444444"
loose-group_replication_start_on_boot=OFF
loose-group_replication_local_address= "server1_ip:33061"
loose-group_replication_group_seeds="server1_ip:33061, server2_ip:33061, server3_ip:33061"
loose-group_replication_bootstrap_group=OFF
report_host=server1_ip
```
* Replace server1_ip, server2_ip, and server3_ip with IPs of given servers
* Replace 00000000-1111-2222-3333-444444444444 with the UUID generated
* Restart MySQL

### Create and Bootstrap Replication User
* Log into MySQL
* Create user - Replace EXAMPLE_PASSWORD with your password  
```
SET SQL_LOG_BIN=0;
CREATE USER 'replication_user'@'%' IDENTIFIED WITH mysql_native_password BY 'EXAMPLE_PASSWORD';
GRANT REPLICATION SLAVE ON *.* TO 'replication_user'@'%';
FLUSH PRIVILEGES;
SET SQL_LOG_BIN=1;
CHANGE MASTER TO MASTER_USER='replication_user', MASTER_PASSWORD='EXAMPLE_PASSWORD' FOR CHANNEL 'group_replication_recovery';
```
* Bootstrap Group Replication  
```
SET GLOBAL group_replication_bootstrap_group=ON;
START GROUP_REPLICATION;
```
* Turn off group_replication_bootstrap_group  
`SET GLOBAL group_replication_bootstrap_group=OFF;`
* Verify replication group members (You should only see the first server at this point)  
`SELECT MEMBER_ID, MEMBER_HOST, MEMBER_STATE FROM performance_schema.replication_group_members;`

### Configure Server 2
* Edit sudo vim /etc/mysql/my.cnf
* Add To end of file
```
[mysqld]

server_id=2
bind-address=0.0.0.0
gtid_mode=ON 
enforce_gtid_consistency=ON
binlog_checksum=NONE

plugin_load_add='group_replication.so'
group_replication_single_primary_mode=OFF
loose-group_replication_group_name="00000000-1111-2222-3333-444444444444"
loose-group_replication_start_on_boot=OFF
loose-group_replication_local_address= "server2_ip:33061"
loose-group_replication_group_seeds="server1_ip:33061, server2_ip:33061, server3_ip:33061"
loose-group_replication_bootstrap_group=OFF
report_host=server2_ip
```
* Replace server1_ip, server2_ip, and server3_ip with IPs of given servers
* Replace 00000000-1111-2222-3333-444444444444 with the UUID generated
* Restart MySQL

* Create replication user - Replace EXAMPLE_PASSWORD with your password  
```
SET SQL_LOG_BIN=0;
CREATE USER 'replication_user'@'%' IDENTIFIED WITH mysql_native_password BY 'EXAMPLE_PASSWORD';
GRANT REPLICATION SLAVE ON *.* TO 'replication_user'@'%';
FLUSH PRIVILEGES;
SET SQL_LOG_BIN=1;
CHANGE MASTER TO MASTER_USER='replication_user', MASTER_PASSWORD='EXAMPLE_PASSWORD' FOR CHANNEL 'group_replication_recovery';
```

* Start Group Replication  
`START GROUP_REPLICATION;`
* Verify replication group members (You should only see the first and second server at this point)  
`SELECT MEMBER_ID, MEMBER_HOST, MEMBER_STATE FROM performance_schema.replication_group_members;`

### Configure Server 3
* Edit sudo vim /etc/mysql/my.cnf
* Add To end of file
```
[mysqld]

server_id=3
bind-address=0.0.0.0
gtid_mode=ON 
enforce_gtid_consistency=ON
binlog_checksum=NONE

plugin_load_add='group_replication.so'
group_replication_single_primary_mode=OFF
loose-group_replication_group_name="00000000-1111-2222-3333-444444444444"
loose-group_replication_start_on_boot=OFF
loose-group_replication_local_address= "server3_ip:33061"
loose-group_replication_group_seeds="server1_ip:33061, server2_ip:33061, server3_ip:33061"
loose-group_replication_bootstrap_group=OFF
report_host=server3_ip
```
* Replace server1_ip, server2_ip, and server3_ip with IPs of given servers
* Replace 00000000-1111-2222-3333-444444444444 with the UUID generated
* Restart MySQL

* Create replication user - Replace EXAMPLE_PASSWORD with your password  
```
SET SQL_LOG_BIN=0;
CREATE USER 'replication_user'@'%' IDENTIFIED WITH mysql_native_password BY 'EXAMPLE_PASSWORD';
GRANT REPLICATION SLAVE ON *.* TO 'replication_user'@'%';
FLUSH PRIVILEGES;
SET SQL_LOG_BIN=1;
CHANGE MASTER TO MASTER_USER='replication_user', MASTER_PASSWORD='EXAMPLE_PASSWORD' FOR CHANNEL 'group_replication_recovery';
```

* Start Group Replication  
`START GROUP_REPLICATION;`
* Verify replication group members (You should all three servers)  
`SELECT MEMBER_ID, MEMBER_HOST, MEMBER_STATE FROM performance_schema.replication_group_members;`
* Database replication should now be working
* Optional - Make test database con server 1 to verify redundancy  
`CREATE DATABASE test_db;`
* Verify on server 2 and 3  
`SHOW DATABASES;`

### Set Virtual IP
* Follow HA Box Redundancy section from [HA proxy lab](https://github.com/aaronleach26/Tech-Journal/wiki/HA-1-and-2) to set up keeplalive

## Installing Wordpress
* On your database boxes complete the following steps

### Create Wordpress database
`CREATE DATABASE wordpress;`
* Grant privileges to replication user created in previous steps
```
GRANT ALL PRIVILEGES ON wordpress.* TO replication_user@%;
FLUSH PRIVILEGES;
```
* Exit MySQL

### Install Wordpress and PHP  
* Complete the following steps on the web servers
```
wget http://wordpress.org/latest.tar.gz
tar xzvf latest.tar.gz
```
* Copy contents of Wordpress directory to /var/www/html
`sudo cp wp-config-sample.php wp-config.php`
* Grant ownership to Apache user and group
`sudo chown -R apache:apache /var/www/html/*`

* Change httpd configuration to allow /var/www/html overrides  
* Edit the /var/www/html section of the /etc/httpd/conf/httpd.conf file  
`AllowOverride None -> AllowOverride All`

* Install and update PHP and Wordpress dependencies  
```
sudo yum install epel-release yum-utils

sudo yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm

yum-config-manager --enable remi-php73

yum install php php-common php-opcache php-mcrypt php-cli php-gd php-curl php-mysqlnd
```

### Configure Wordpress
* Edit /var/www/html/wp-config.php
```
/** The name of the database for WordPress */
define('DB_NAME', 'wordpress');

/** MySQL database username */
define('DB_USER', 'replication_user');

/** MySQL database password */
define('DB_PASSWORD', 'password');
```
* Change 'password' to the password you set to your replication_user
* Restart httpd

### Configure SELinux to allow http comminucation with MySQL database
```
setsebool -P httpd_can_network_connect_db=1

systemctl restart httpd
```

## Reflection
* [[Availability and Redundancy Security Reflection]]

## Resources
* https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-on-centos-7
* https://www.vultr.com/docs/configure-mysql-group-replication-on-ubuntu-20-04
