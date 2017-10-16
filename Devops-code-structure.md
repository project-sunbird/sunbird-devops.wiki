### Ansible Structure

Sunbird devops is split across two repositories. 
- [Public repo](https://github.com/project-sunbird/Sunbird-devops/)
  + [Ansible roles](https://github.com/project-sunbird/sunbird-devops/tree/master/ansible/roles).
  + [Ansible playbooks](https://github.com/project-sunbird/sunbird-devops/tree/master/ansible).
  + [Simple deployment scripts](https://github.com/project-sunbird/sunbird-devops/tree/master/deploy).
  + [Docker Image scripts](https://github.com/project-sunbird/sunbird-devops/tree/master/images).
  + [Azure ACS engine scripts](https://github.com/project-sunbird/sunbird-devops/tree/master/cloud/azure/arm) which help in setting up Docker swarm on Azure.
- Private repo
  + [Ansible inventories](https://github.com/ekstep/sunbird-devops/tree/master/ansible/inventories).
  + [Deployment pipeline scripts](https://github.com/ekstep/sunbird-devops/tree/master/pipelines).

### Ansible Inventory structure

Following inventory structure is used.

```shell
`-- inventories
    `-- dev  #name of the environment
    |   `-- group_vars
    |   |   `-- dev-es.yml  # DEV ES specific vars
    |   |   `-- dev.yml  # DEV specific vars
    |   `-- hosts  # Ansible inventory definition
    |   `-- secrets.yml  # DEV secrets, encrypted using Ansible vault
```

Default values for variables should be put in `{role}/defaults/main.yml`.

### Service deploy script flow

[[ images/Sunbird service deploy script flow.png ]]

Image: [Edit Link](https://docs.google.com/drawings/d/1klEw7aN0Y0jSmSlUoZdATLwQQ9PnN-6-cXi_MrrQDIc/edit)