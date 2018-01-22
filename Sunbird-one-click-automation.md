# Objective:
  Make the sunbird installation initial setup more easy, reliable and efficient. Reduce the sunbird consumer side complexity during the initial setup. 


# Key Features :
 * Main Config File (MCF) 
 * Sunbird Setup Script (SSS)


## Main Config File (MCF): ##

   It is an variable file(json) which will be used  in the Sunbird Setup Script (SSS). It is passed as an external config to all the ansible-playbook commands using `--extra-vars "@some_file.json"`. All the variables in this config file are more generalized without any duplication. These are passed to the `<implementation-name>-devops/ansible/inventories/<environment-name>/group_vars/<environment-name>` file. Purpose of doing this way is to reduce the effort of updating the repetitive values of the variables in the group_vars. Explained in detail below with example.


```
Example:

Problem Statement: Currently, on the medium scale deployment for sunbird, all the databases are
running on the same machine. Sunbird consumer should update the group_vars file with the private ip 
of db's (ex: 10.10.0.1) on many places as listed below. 

cassandra_host:         10.10.0.1
elasticsearch_host:     10.10.0.1
postgresql_host:        10.10.0.1
mongodb_host:           10.10.0.1

Solution: Using Main Config File (MCF) we can overcome with above problem. We create the 
new variable inside the MCF(for ex: db_ip=10.10.0.1) and it will get used inside the group_var file .
Below example describes more how the MCF is configured.

Suppose, inside the MCF i assigned a new variable which is `db_ip: 10.10.0.1`.
And the group_vars file will look like

cassandra_host:      "{{db_ip}}"
elasticsearch_host:  "{{db_ip}}"
postgresql_host:     "{{db_ip}}"
mongodb_host:        "{{db_ip}}"


Conclution: When ever we run the  ansible-playbook command both MCF and group_var file is used. 
All the  variables in MCF are injected to the group_var file.
```


## Sunbird Setup Script (SSS): 
   It is a Master shell script which will internally call and execute many other shell scripts to setup the sunbird. Sunbird consumer will be running only Sunbird Setup Script (SSS) and the deploy-core.sh(not part of SSS)  scripts to bring the entire environment up and running. SSS reads the <implementation-name> and <env> from the Main Config File (MCF) and pass as Command Line arguements to the other shell scripts inside the Sunbird Setup Script (SSS). Sample SSS looks like below.

```
Example:
imp=`awk '/implementation_name/{print $NF}'`
env=`awk '/env/{print $NF}'`
implementation=$imp"-devops"
./geneate_config.sh $imp $env
./deploy-apis.sh $implementation/ansible/inventories/$env
```

**Options For SSS**:

`-S`   :   Runs the particular script (ex: ./SSS.sh -S api)


By the time Sunbird Setup Script (SSS) is executed succesfully, below items should be up and running.
```
generate_config.sh     (Create a configuration folder on app server)
install-deps.sh        (Install docker,ansible and other prerequisites)
install-dbs.sh         (Install cassandra,elasticsearch and postgress databases)
init-dbs.sh            (Initialize databases)
deploy-api.sh          (provision api-manger, deploy api-manager , onboard consumers and api's). Make sure JWT 
                        token copied  to a seperate file. 
deploy_proxy.sh        (setup nginx)
provision-keycloak.sh  (Install keycloak)
deploy-keycloak-vm.sh  (Deploy keycloak jar file )
```
 
NOTE: Keycloak realm import, SSO user creation  and deploy-core.sh are pending  manual steps after succesfully completion of executing the Sunbird Setup Script (SSS).



Action items: 
Create Main Config File (MCF).
Update the group_vars and hosts files. 
Create Sunbird Setup Script (SSS).
Use getops inside the SSS script.
Ansible installation fix
JWT token copying to the file.
Status of each subtask in a file.














   


 
  
 
 

