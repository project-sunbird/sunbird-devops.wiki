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

Following inventory structure is used:

```shell
`-- inventories
    `-- {env}  #name of the environment
    |   `-- group_vars
    |   |   `-- {env}-es.yml  # ES specific variables
    |   |   `-- ...
    |   |   `-- ...
    |   |   `-- {env}.yml  # Variables
    |   `-- hosts  # Ansible inventory definition
    |   `-- secrets.yml  # Secrets, encrypted using Ansible vault
```

Default values for variables should be put in `{role}/defaults/main.yml`.

### Deployment Pipeline scripts
- Sunbird environments are managed using Jenkins.
- Pipeline scripts for various tasks ranging from deployment, taking DB backups to purging old logs, etc.
- [This wiki](https://github.com/project-sunbird/sunbird-devops/wiki/Sunbird-Build-and-Deployment-Pipeline-Overview#build-pipeline) explains how the Sunbird CI pileline has been setup using Jenkins.

### Service deploy script flow

[[ images/Sunbird service deploy script flow.png ]]

Image: [Edit Link](https://docs.google.com/drawings/d/1klEw7aN0Y0jSmSlUoZdATLwQQ9PnN-6-cXi_MrrQDIc/edit)

Sunbird service deployment happens as follows:
- When a service deployment is triggered, Jenkins slave runs the corresponding ansible playbook.
- The playbook connects to Docker swarm manager over SSH.
- It then creates the necessary configs, secrets, stack files to deploy the service.
- Runs stack deploy.
- The stack deploy will start the corresponding service in Docker swarm agents as per the stack definition (image, replications, resource constraints, etc).

### Custom images
- Custom images of open-source libraries/tools – like nginx, kong, etc – are present in [images](https://github.com/project-sunbird/sunbird-devops/tree/master/images) directory.
- Customizing an image involved the following (illustration uses the sunbird proxy image created using nginx):
  - [`Dockerfile`](https://github.com/project-sunbird/sunbird-devops/tree/master/images/proxy/Dockerfile): Defines how the image should be built.
  - [`Jenkinsfile.build`](https://github.com/project-sunbird/sunbird-devops/blob/master/images/proxy/Jenkinsfile.build): Jenkins pipeline script which uses the docker file to build the image and upload it to docker hub.
  - [`Jenkinsfile.silver`](https://github.com/project-sunbird/sunbird-devops/blob/master/images/proxy/Jenkinsfile.silver): Jenkins pipeline script which tags the specified version of the image as [`silver`](https://github.com/project-sunbird/sunbird-devops/wiki/Sunbird-Build-and-Deployment-Pipeline-Overview#sunbird-image-tags-and-quality).
  - [`Jenkinsfile.gold`](https://github.com/project-sunbird/sunbird-devops/blob/master/images/proxy/Jenkinsfile.gold): Jenkins pipeline script which tags the specified version of the image as [`gold`](https://github.com/project-sunbird/sunbird-devops/wiki/Sunbird-Build-and-Deployment-Pipeline-Overview#sunbird-image-tags-and-quality).
