## Issues and solutions:
### Error when trying to use pyspark on hdfs files

Error produced in the PySpark consul by:
```   
>>> fn_txt = 'hdfs://nameservice1/user/some_text_file.txt'   
>>> l = sc.textFile(fn_txt)  
>>> l.count()
```

**Problem:**
- the Hadoop cluster node we worked on is not a Spark gateway.
- The value of this command "hdfs getconf -confKey fs.defaultFS" when ran from a command line and checking spark.eventLog.dir "hdfs://namenode:8021/directory" under /etc/spark/conf/spark-default.conf were not same.

**Solution:**
Administrator need to [make the Hadoop node we are working on both Yarm and Spark gateway](http://www.cloudera.com/content/www/en-us/documentation/enterprise/latest/topics/cm_mc_role_instances.html)

**Example** for adding a gateway for spark to provide to the admin team:
You can go to Spark service from Cloudera Manager
Then: Spark-> Instances-> Click on Add Role Instances >Select the node you want to be a gateway> Continue->Done.
Once a gateway is Installed for spark service. Go to Spark->Actions->Deploy Client Config.