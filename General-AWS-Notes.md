# General AWS Notes  
### Note related to issues found while starting EC2 instance

__No pip3 (and general update)__   
   
Ubuntu instance (g4dn)   
```bash 
sudo apt-get update && sudo apt-get dist-upgrade
sudo apt full-upgrade
sudo apt install -y python3-pip python3 python3-setuptools build-essential libssl-dev libffi-dev python3-dev python3-venv

sudo reboot
```   

__Create a new user__    
[Based on AWS instructions](https://aws.amazon.com/premiumsupport/knowledge-center/new-user-accounts-linux-instance/)   
SSH to the new instance using the `ubuntu` username   
then:   
```bash   
sudo adduser <user name> --disabled-password
sudo usermod -aG sudo <user name>
sudo su - <user name>
mkdir .ssh
chmod 700 .ssh
touch .ssh/authorized_keys
chmod 600 .ssh/authorized_keys
sudo passwd <user name>
sudo usermod -aG sudo <user name>
