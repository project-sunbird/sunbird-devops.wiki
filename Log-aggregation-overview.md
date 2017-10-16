## Tech Stack

* ELK: Log Aggregation
  * [Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html) : Log storage and search APIs
  * [Logstash](https://www.elastic.co/guide/en/logstash/current/index.html): Transforms logs into structured data to be stored in elsticsearch
  * [Kibana](https://www.elastic.co/guide/en/kibana/current/index.html): UI to search logs and visualise data
* [Logspout](https://github.com/gliderlabs/logspout): Ship logs from containers
* [Filebeat](https://www.elastic.co/guide/en/beats/filebeat/current/index.html): Ship logs from VMs
* [Oauth proxy](https://github.com/bitly/oauth2_proxy): Google auth for accessing kibana

Please try this simple walkthrough tutorial to get hands on experience on log aggregation https://botleg.com/stories/log-management-of-docker-swarm-with-elk-stack/

## Overview

[[ images/Sunbird Log Aggregation.png ]]

Image : [Edit Link](https://docs.google.com/drawings/d/1JHQStdRTlvfxfQ-C6mlf9iEC6diaT0QagdN6XU1EIkI/edit)

### Logstash setup

* Logstash is run as a service inside the docker swarm
* Logstash service is run with [syslog input plugin](https://www.elastic.co/guide/en/logstash/current/plugins-inputs-syslog.html) which enables logstash to acts as syslog server
* Logstash's syslog port is published in swarm and this available on swarm worker nodes. There is a internal TCP load balancer for all the worker nodes. This load balancer exposes logstash to services outside the swarm

### Collecting logs from containers in docker swarm

* Logspout is run on all worker nodes by deploying it as [global replication mode] service (https://docs.docker.com/engine/swarm/how-swarm-mode-works/services/#replicated-and-global-services) in docker swarm
* Logspout container on each server communicates to docker engine using docker APIs and fetches logs from all containers running on its host server
> Note: `docker service logs` or `docker logs` returns logs written to `stdout` and `stderr`. Hence all the services / containers running inside docker swarm should have logs written to `stdout` for informational logs and `stderr` for error logs
* Logspout pushes the logs to Logstash using syslog protocol. Example config `syslog+tcp://logger_logstash:51415`
* Logstash parses logs to structure the data and pushes the structured logs to elasticsearch

[[ images/logspout-logstash-elasticsearch-kibana.png ]]

Image Source: https://jujucharms.com/u/lazypower/logspout/

### Collecting logs from services outside docker swarm

* Services running outside the swarm (stateful service like databases) should have logs directed to `/var/syslog`
* Filebeat installed on all servers is configured to fetch logs from `/var/syslog` and push to logstash
* Logstash parses logs to structure the data and pushes the structured logs to elasticsearch

[[ images/filebeat-logstash-elasticsearch-kibana.png ]]

Image Source: https://logz.io/blog/filebeat-vs-logstash/