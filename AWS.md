# AWS

### Setup a new instance  
#### Create a new user
SSH to the new instance using the `ubuntu` username   
then:   
```bash   
sudo adduser <user name> --disabled-password
sudo su - <user name>
mkdir .ssh
chmod 700 .ssh
touch .ssh/authorized_keys
chmod 600 .ssh/authorized_keys
sudo passwd <user name>
sudo usermod -aG sudo <user name>
```   
