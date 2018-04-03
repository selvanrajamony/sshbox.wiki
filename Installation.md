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

**2. Access the keybox docker image**

Open browser to https://<server_ip>:8000

#Image

**3.Login to the application**

Login with default password 

username:admin
password:changeme

set a new password for the keybox application

#Image

optionally if you require multiple user and profiles to access the keybox application create them in the  application

**4. Run keybox as a services**

cp /opt/KeyBox-jetty/jetty/bin/jetty.sh /etc/init.d/keybox
echo "JETTY_HOME=/opt/KeyBox-jetty/jetty" > /etc/default/keybox
service keybox start
service keybox stop

#Image

**5. KeyBoxConfig properties setup**

Edit the KeyBoxConfig.properties file and change the below values

/opt/KeyBox-jetty/jetty/keybox/WEB-INF/classes/KeyBoxConfig.properties
enableInternalAudit=true
oneTimePassword=disable
keyManagementEnabled=false

service keybox start
service keybox stop

forceUserKeyGeneration=false
resetApplicationSSHKey=true
privateKey=/opt/keys/id_rsa
publicKey=/opt/keys/id_rsa.pub
defaultSSHPassphrase=

service keybox stop

**6. Create a sshbox base docker image**

commit all your changes to create a sshbox base docker image

#docker commit <container_id> sshbox:base

**## Part II - Create sshbox docker image for accounts**

Now we have a base docker image created for sshbox, with this we have to create images for individual accounts (keypairs) by binding the keypair for each account into the sshbox:base docker image.

**1. Binding the keypairs**

Copy the key files private(id_rsa) and public(id_rsa.pub), to a /opt/sshkeys/

/opt/sshkeys/id_rsa
/opt/sshkeys/id_rsa.pub

**2. Create keybox docker image for each accounts**

Run the shell script /opt/sshbox.sh, which will ask to enter a account name. provide one and your image for that account will be created
Same way you can create the images for all the accounts one by one, by copying the keyfiles of the account into /opt/sshkeys/ and run the /opt/sshbox.sh shellscript.

Usage:

Access and Manage multiple account 

You can access the keybox application and connect the respective accounts aws instances using the web frontend Open browser to https://<server_ip>





list view - will display the accounts that can be connected via sshbox and also display the currently active accounts that can connected

launch view - incase if the account is inactive, you can launch the containers for an specific account upon launch you will be provided with the link to access the login page of that accounts keybox application.




Once a account is active The other users can connect to the same container from list view.





login to keybox with the credentials 

Adding EC2 instances to keybox and connecting it

 








Credits:

https://github.com/skavanagh/KeyBox
