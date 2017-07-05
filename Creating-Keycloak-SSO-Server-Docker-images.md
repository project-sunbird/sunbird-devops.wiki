### Docker swarm setup
* Docker swarm is running in azure
* login id is shailesh
* Shashank can give you access

### Instructions
Following the instructions from this [keycloak blog post](http://blog.keycloak.org/2015/04/running-keycloak-cluster-with-docker.html)

### Docker install
Already done. Skipped

### Starting docker daemon
Already done. Skipped

### Using Docker client
Need to set env vars to allow the Docker client to communicate with the daemon.

    export DOCKER_HOST=tcp://172.16.0.5:2375

- Where the IP address was one of the public interfaces of the Docker host system.
- Selected IP address from `ip addr` (picked the eth0 address): `172.16.0.5`

#### List containers
    docker ps

Since there were no containers started the output was empty.

### Start Postgres container
    docker run --name auth_postgres \ 
               -e POSTGRES_DATABASE=keycloak \
               -e POSTGRES_USER=keycloak \
               -e POSTGRES_PASSWORD=password \ 
               -e POSTGRES_ROOT_PASSWORD=ekstep@170705 \ 
               -d postgres
