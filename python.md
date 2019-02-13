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
$ wget https://www.python.org/ftp/python/3.7.2/Python-3.7.2.tgz
$ tar xvf Python-3.7.2.tgz
$ cd Python-3.7.2
$ ./configure --enable-unicode=ucs4 --enable-shared --enable-optimizations --with-ensurepip=install --prefix=/home/user/python/Python-3.7.2 LDFLAGS="-Wl,-rpath=/home/user/python/Python-3.7.2/lib"
$ make && make altinstall
```   
Add to `.bash_profile`   
```
export PYTHON27="$HOME/python/Python-3.7.2/bin"
PATH=$PATH:$PYTHON37
export PATH
```   
Make sure the latest setuptools and pip are installed and install packages:     
```
$PYTHON37/python -m ensurepip    
$PYTHON37/pip install --upgrade setuptools pip
$PYTHON37/pip install --upgrade virtualenv wheel
$PYTHON37/pip install --upgrade pysam matplotlib pandas cython scipy
$PYTHON37/pip install --upgrade jupyter scikit­-learn datarobot seaborn numpy
# Note that impyla will not work with the latest thrift package 
$PYTHON37/pip install --upgrade vertica_python thrift==0.9.3 impyla bs4 avro
# If you are having issues with bs4 run
$PYTHON37/pip install --upgrade --force-reinstall bs4
```   
## Using Pandas to look at Hadoop data
```
#!/usr/bin/env python
from impala.dbapi import connect
import pandas as pd
import pandas_profiling as ppd
import seaborn as sns
import numpy as np
import matplotlib.pyplot as plt

SQL_CMD = 'select * from db_name.table_name limit 10'

impyla_conn = connect(host='impalad.host.com',auth_mechanism='GSSAPI')
impyla_curr = impyla_conn.cursor()
df = pd.read_sql_query(SQL_CMD, impyla_conn)

# Adjust DataFrame params
pd.options.display.max_columns = 300

impyla_curr.close()
impyla_conn.close()

print('Done')
```   

# Packaging code
After creating the `setup.py`   
use the `pip install -e path_to_package` to install the package in   
developer mode (developer mode allows simple update of the package)   
Do not run `python setup.py`, when I did that the autocomplete functionality   
of PyCharm did not work well     