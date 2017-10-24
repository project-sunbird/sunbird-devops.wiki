## Logical View

[[ images/Sunbird Solution Deployment.png ]]

Image: [Edit Link](https://docs.google.com/drawings/d/1cXjpQ6ck1rRrTHCC953zftP_MNmr8FHQUEMyES2tAzA/edit)

## Deployment architecture guidelines

* Docker swarm is the orchestration engine chosen for running containers. Docker swarm is simpler and easier to learn compared to kubernetes as it has APIs similar to other docker tools like docker compose.
* All the stateless services are run as docker containers inside swarm
> Keycloak is an exception, due to challenges faced in dockerizing keycloak
* All stateful services like databases are run on VMs directly
> Monitoring services prometheus and grafana are an exception as it was easier manager services using service discovery provided by docker swarm

## Deployment environments view

[[ images/Sunbird deployment environments.png ]]

> Note: Jenkins slaves are run inside each environment. Please look at build and pipeline docs for details

## Architecture diagram

[[ images/Sunbird deployment architecture.jpg ]]

