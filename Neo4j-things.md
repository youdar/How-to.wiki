# Things related to Neo4j

### Changing Database
Often one wants to test several graph models to do that do:   
- stop neo4j: `$NEO4J_HOME/bin/neo4j stop`   
- In `$NEO4J_HOME/conf/neo4j.conf` add `dbms.active_database=graph_test.db`   
  under `#dbms.active_database=graph.db`    
- Then start Neo4j: `$NEO4J_HOME/bin/neo4j stop`    

### Setting AWS Neo4j Community instance
* [Installation process](https://neo4j.com/docs/operations-manual/current/configuration/file-locations/) 
* [Download page](https://neo4j.com/download-center/#releases) 
* [Hosting Neo4j on EC2 on AWS﻿﻿](https://neo4j.com/developer/neo4j-cloud-aws-ec2-ami/) 
* [Amazon Market Place](https://aws.amazon.com/marketplace/pp/B071P26C9D) 