### **Part I - Create the sshbox base docker image**

1. Installing keybox application in a docker image
2. Access the keybox docker image
3. Login to the application
4. Run keybox as a services using jetty
5. KeyBoxConfig properties setup
6. Create a sshbox base docker image

### **Part II - Create sshbox docker image for accounts**

1. Binding the keypairs
2. Create keybox docker image for each accounts

## **Prerequisites**

1. docker - install docker 
2. django - install django 

## Part I - Create the sshbox base docker image

**1.Installing keybox application in a docker image**

* FROM Ubuntu 16.04
* docker run -it -d -p 8000:8443 ubuntu
* apt-get update
* apt-get upgrade -y
* apt-get install openjdk-8-jre-headless -y
* apt-get install wget -y
* apt-get install -y vim
* apt-get install -y net-tools
* cd /opt
* wget https://github.com/skavanagh/KeyBox/releases/download/v2.90.02/keybox-jetty-v2.90_02.tar.gz
* tar xvf keybox-jetty-v2.90_02.tar.gz
* cd KeyBox-jetty/
* ./startKeyBox.sh

2. Access the keybox docker image
Open browser to https://<server_ip>:8000
![](/data/CK/owncloud/CK-SA_Team/sshkeybox/screen_shots/keybox.png)