# Python things

When working in environment that you have no root permissions
but still need python that is newer than the 2.6.6 that is installed in many corporate machines
the following method might help

## Installing python in a folder 
Based on   
https://gist.github.com/ckandoth/f25c7469f23e63e34bee346fcb10ec29   
http://cdb-query.readthedocs.io/en/latest/install_source.html   
https://danieleriksson.net/2017/02/08/how-to-install-latest-python-on-centos   

Installing python to a local folder   
```
$ cd
$ mkdir python
$ export PYTHON_BASE="$HOME/python"
```   
Copy the python into this new folder and unzip it   
```
$ wget http://python.org/ftp/python/2.7.14/Python-2.7.14.tar.xz
$ tar xf Python-2.7.14.tar.xz
or
$ wget http://python.org/ftp/python/2.7.14/Python-2.7.14.tgz
$ tar -xvzf Python-2.7.14.tgz
```   
Configure, build, and install into a properly versioned subdirectory:   
```
$ cd Python-2.7.14
# If you have root permissions:
$ ./configure --prefix=$PYTHON_BASE/Python-2.7.14 --enable-shared --enable-unicode=ucs4 LDFLAGS="-Wl,-rpath=-rpath=$PYTHON_PREFIX/lib"
# If not:
./configure --prefix=$PYTHON_BASE/Python-2.7.14 
$ make && make install
# or
$ make && make altinstall
```   
Add to `.bash_profile`   
```
export PYTHON27="$HOME/python/Python-2.7.14/bin"
PATH=$PATH:$PYTHON27
export PATH
```   
Make sure the latest setuptools and pip are installed and install packages:     
```
$PYTHON27/python -m ensurepip    
$PYTHON27/pip install --upgrade setuptools pip
$PYTHON27/pip install --upgrade virtualenv wheel
$PYTHON27/pip install --upgrade pysam matplotlib pandas cython scipy
$PYTHON27/pip install --upgrade jupyter scikit­-learn datarobot seaborn numpy
# Note that impyla will not work with the latest thrift package 
$PYTHON27/pip install --upgrade vertica_python thrift==0.9.3 impyla bs4 avro
```   