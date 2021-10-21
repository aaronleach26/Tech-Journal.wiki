# Web Application and Database Redundancy

## Installing MySQL
* Install MySQL server  
`sudo apt install mysql-server`
* Configure MySQL securely  
'sudo mysql_secure_installation'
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




### Set virtual IP
* 

## Installing Wordpress
* 

## Reflection
* [[Availability and Redundancy Security Reflection]]

## Resources
* https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-on-centos-7
* https://www.vultr.com/docs/configure-mysql-group-replication-on-ubuntu-20-04
