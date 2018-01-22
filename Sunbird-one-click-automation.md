Objective: Make the sunbird installation initial setup more easy, reliable and efficient. Reduce the sunbird consumer side complexity during the initial setup. 

Key Features :
 Main Config File (MCF) 
 Sunbird Setup Script (SSS)


Main Config File (MCF): 
  It is an ansible variable file(json) which will be used  in the Sunbird Setup Script (SSS). It is passed as an external config to all the ansible-playbook commands using `--extra-vars "@some_file.json"`. All the variables in this config file are more generalized without any duplication. These are passed to the `<implementation-name>-devops/ansible/inventories/<environment-name>/group_vars/<environment-name>` file. Purpose of doing this way is to reduce the effort of updating the repetitive values of the variables in the group_vars. Explained in detail below with example.

```
Example:

Problem Statement:

cassandra_host:         10.10.0.1
elasticsearch_host:     10.10.0.1
postgresql_host:        10.10.0.1
mongodb_host:           10.10.0.1

Currently, on the medium scale deployment for sunbird, all the databases are running on the same machine. Sunbird consumer should update the group_vars file with the private ip of db's (ex: 10.10.0.1) on many places as listed above. 
```

 

 
 

