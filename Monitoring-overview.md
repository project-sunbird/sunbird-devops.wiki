## Tech Stack

* [Prometheus](https://prometheus.io/docs/introduction/overview/): Collect and store metrics as time series data, execute monitoring checks and generate alerts
* [Prometheus Alert Manager](https://prometheus.io/docs/alerting/alertmanager/): Alert grouping, de-duplication and dispatch to alert receivers via slack, mail, pagerduty etc
* [Grafana](https://grafana.com/): Visualisation of time series metrics and dashboards

Try this simple walkthrough of prometheus setup to get hands on experience https://github.com/stefanprodan/dockprom

Look at [[ Prometheus overview ]] for high level view

## Sunbird monitoring setup

[[ images/Sunbird Monitoring.png ]]

Image: [Edit Link](https://docs.google.com/drawings/d/1XKsZ-9qQ1SSG-z0vIiNyRcyoEg7SdSMUvKXKEvNUaDE/edit)

### Deployment strategy

* The monitoring components listed above are deployed as a service in docker swarm. 
* These services store data on disk. A Directory from swarm agent node is mounted as a volume inside container so that data is not lost when container restarts
* We have labelled the swarm agents to ensure these services always start on the same worker node


### Monitoring servers

[Node exporter](https://github.com/prometheus/node_exporter) is used for exposing host metrics like cpu, memory, disk, network etc

* Docker swarm agents: Node exporter is run on all worker nodes by deploying it as [global replication mode] service (https://docs.docker.com/engine/swarm/how-swarm-mode-works/services/#replicated-and-global-services) in docker swarm
* Other servers: Node exporter is installed as service in all the other servers using ansible

### Monitoring containers

[Cadvisor](https://github.com/google/cadvisor) is used for exposing container metrics like cpu, memory, disk, network etc. Cadvisor exporter is run on all worker nodes by deploying it as [global replication mode] service (https://docs.docker.com/engine/swarm/how-swarm-mode-works/services/#replicated-and-global-services) in docker swarm

### View of server and container monitoring

[[ images/docker-monitoring-prometheus.png ]]

Image Source: https://stefanprodan.com/2016/a-monitoring-solution-for-docker-hosts-containers-and-containerized-services/

### Monitoring services

Prometheus community has lot of open source [exporters](https://prometheus.io/docs/instrumenting/exporters/#other-monitoring-systems) for monitoring well known use cases. Sunbird has few homegrown [exporters](https://github.com/project-sunbird?q=exporter) for few advanced cases

### Discovering services inside docker swarm

Each service deployed in docker swarm would have DNS entry for 

* `<service-name>`: This will resolve to single virtual IP of this service inside the network. This VIP is load balanced across all the containers running in swarm using [IPVS](http://www.linuxvirtualserver.org/software/ipvs.html)
* `tasks.<service-name>`: This will resolve to multiple  IP address each pointing to each container running for this service. If you are interested in collecting metrics from each containers instance, you can use prometheus [dns_sd_config](https://prometheus.io/docs/operating/configuration/#%3Cdns_sd_config%3E) and `tasks.<service-name>`

[[ images/docker-swarm-service-discovery-prometheus.jpg ]]

Image Source: https://www.slideshare.net/Docker/monitoring-the-prometheus-way-julius-voltz-prometheus

