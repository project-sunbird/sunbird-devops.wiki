## Logical View

[[ images/Sunbird Solution Deployment.png ]]

Image: [Edit Link](https://docs.google.com/drawings/d/1cXjpQ6ck1rRrTHCC953zftP_MNmr8FHQUEMyES2tAzA/edit)

## Deployment architecture guidelines

* Docker swarm is the orchestration engine chosen for running containers. Docker swarm is simpler and easier to learn compared to kubernetes as it has APIs similar to other docker tools like docker compose.
* All the stateless services are run as docker containers inside swarm
> Note: Keycloak is an exception, due to challenges faced in dockerizing keycloak
* All stateful services like databases are run on VMs directly
> Note: Monitoring services - prometheus & grafana are an exception as it is easier to monitor the services using service discovery provided by docker swarm

## Deployment environments view

[[ images/Sunbird deployment environments.png ]]

Image: [Edit Link](https://docs.google.com/drawings/d/1wFU5zM-4EgAI8jyWQKyzgjfPWV3e03PXXNw-H811GSE/edit)

> Note: Jenkins slaves are run inside each environment. Please look at build and pipeline docs for details

## Architecture diagram

[[ images/Sunbird deployment architecture.png ]]

