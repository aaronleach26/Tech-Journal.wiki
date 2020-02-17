# Set up Box
* Link to [Docker Lab](https://docs.google.com/document/d/131vVx84XJg8XBluscMAXkxtUtanpps6vhLVJliQcFPY/edit?usp=sharing)
* Setup and network the box - docker01-aaron and 10.0.5.12
* Make sure you use _adduser_ and not _useradd_ also the sudoer group is "sudo"
# Installing Docker
* Update the list of existing packages with _sudo apt update_
* Install the prerequisite packages for docker _sudo apt install apt-transport-https ca-certificates curl software-properties-common_
* Add the key for the Docker respiratory with _curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -_
* Download the Docker Repository _sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"_
* Update the packages again with _sudo apt update_
* Check that you are using the right repo with _apt-cache policy docker-ce_
* Install Docker with _sudo apt install docker-ce_
* Check Docker is running with the systemctl command
# Using Docker
* Add your user to the docker group with _usermod -aG docker aaron_
* Check the docker version with he intuitive command _docker version_
* _docker run_ will make a new container and run whatever yo have following that command
* Install the dokcer-ompose package with _sudo apt get install docker-compose_
* To pull down an archlinux based image use _docker run --rm archlinux:latest /bin/echo "HELLO SYS265"_
* The linux kernel will be the same for the container as the OS because the container is in the same enviorment
* Open up the port for the docker container with _sudo ufw enable_, _sudo allow port 32768/tcp_, _sudo allow port 5000/tcp_, and _sudo ufw relaod_
* You should be able to access docker through the web on mgmt01 or wks01
# Setting up Wordpress
* Make a directory with a file docker-compose.yml in it
* In the file put `
version: '3.3'

services:
   db:
     image: mysql:5.7
     volumes:
       - db_data:/var/lib/mysql
     restart: always
     environment:
       MYSQL_ROOT_PASSWORD: somewordpress
       MYSQL_DATABASE: wordpress
       MYSQL_USER: wordpress
       MYSQL_PASSWORD: wordpress

   wordpress:
     depends_on:
       - db
     image: wordpress:latest
     ports:
       - "8000:80"
     restart: always
     environment:
       WORDPRESS_DB_HOST: db:3306
       WORDPRESS_DB_USER: wordpress
       WORDPRESS_DB_PASSWORD: wordpress
       WORDPRESS_DB_NAME: wordpress
volumes:
    db_data: {}
`
* Run _docker-compose up -d_ and if your config file is not working it will tell you
* Open up port 8000 on the firewall
* Log into Wordpress through the web from another machine like mgmt01 or wks01 and follow the instructions to make your website
`cofiwnsjbsknfvbsnk`