# Pycharm related tip and tricks

## Setup to work with svn and private ssh key

* Use **puttygen** to generate SSH-2 RSA private and public keys (do not use pass-phrase)
    * The private key should be somewhere in your windows machine (you can create a ssh folder to store the private keys)
    * The public key in `"svn server name"/<username>/.ssh/authorized_keys`
* Make sure **putty** is in the environment variable path
* Make sure **TortuousSVN** configuration is OK
    * right-click on any folder and select `TortuousSVN -> Settings`
    * Go to Network and in the SSH Client put `"C:\Program Files\TortoiseSVN\bin\TortoisePlink.exe"`
    * add to `%APPDATA%\Subversion\config` under [tunnels], `ssh = "C:/Program Files/TortoiseSVN/bin/TortoisePlink.exe"`
* Use **putty** to create ssh connection for the SVN
    * Start **putty** 
    * In the Session - Host Name enter: <user_namel>@"svn server name"
    * In Connection -> SSH -> Authentication - Private key file for authentication : browse to the private key you generated in first step
    * save Session
    * Use **Pageant** to save passphrase for automatic login
* Save the session as 'xxx_svn', it will be used when checking out files from xxx svn servers

Now when you update and commit from PyCharm, it will automatically use the   
from the command line you can checkout using:  
`svn co svn+ssh://xxx_svn/repository_name `

## Developing on Cloudera Hadoop using pyspark
When developing on a Cloudera Hadoop Cluster one need to setup the Project environment (remote environment) with the 
Hadoop python and add the to it the PySpark.
One also need to set the ***Tools -> Deployment -> Configuration*** with the Hadoop Cluster information (This will allow copying the code to the Hadoop)

```
Note 
To deploy the python program you should use ***spark-submit***
```