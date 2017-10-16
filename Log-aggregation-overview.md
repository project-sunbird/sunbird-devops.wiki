## Tech Stack

* ELK: Log Aggregation
  * [Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html) : Log storage and search APIs
  * [Logstash](https://www.elastic.co/guide/en/logstash/current/index.html): Transforms logs into structured data to be stored in elsticsearch
  * [Kibana](https://www.elastic.co/guide/en/kibana/current/index.html): UI to search logs and visualise data
* [Logspout](https://github.com/gliderlabs/logspout): collecting logs from containers
* [Filebeat](https://www.elastic.co/guide/en/beats/filebeat/current/index.html): collecting logs from VMs

Please try this simple walkthrough tutorial to get hands on experience on log aggregation https://botleg.com/stories/log-management-of-docker-swarm-with-elk-stack/

## Overview

[[ images/Sunbird Log Aggregation.png ]]

Image : [Edit Link](https://docs.google.com/drawings/d/1JHQStdRTlvfxfQ-C6mlf9iEC6diaT0QagdN6XU1EIkI/edit)

### Collecting logs from containers in docker swarm

* Logspout is run on all worker nodes by running as [global replication mode](https://docs.docker.com/engine/swarm/how-swarm-mode-works/services/#replicated-and-global-services) in docker swarm
* Logspout container on each server communicates to docker engine using docker APIs and fetches logs from all containers running on its host server
* Logstash is run as a service inside the docker swarm
* Logstash service is run with syslog input plugin which enables logstash to acts as syslog server
* Logspout pushes the logs to Logstash using syslog protocol
* Logstash parses logs to structure the data and pushes structured logs to elasticsearch
