## Overview

[[ images/Sunbird kong request metrics monitoring.png ]]

Image: [Edit Link](https://docs.google.com/drawings/d/1okPlzfFQG-6nM3O4iMWn59c08ID5p-zhvgMtlZXc_So/edit)

## Tech stack

* [Kong statsd plugin](https://getkong.org/plugins/statsd/)
* [Statsd exporter](https://github.com/prometheus/statsd_exporter)

Please read about [statsd spec](https://github.com/b/statsd_spec) to understand the process

## Process

* APIs onboarded in is configured to send metrics in statsd format for each HTTP request. These metrics include
  * response status code per API
  * response time per API
  * [Others](https://github.com/project-sunbird/sunbird-devops/blob/c4d38b56ee237cae5668fc0c6a5fd6b408ec06bc/ansible/roles/kong-api/defaults/main.yml#L5)
```
kong.compositeSearch.request.status.200:1|c
kong.compositeSearch.latency:12|c
```
* Statsd exporter aggregates these per request metrics over configured time period like 10s and exposes this in `/metrics` HTTP endpoint. It has a mapping which converts metrics from statsd format to prometheus metric format. Example

```yml
# Config
- match: kong.*.request.status.*
  labels:
    name: "kong_request_status_count"
    api: "$1"
    status_code: "$2"
- match: kong.*.latency
  labels:
    name: "kong_latency_time"
    api: "$1"
...
```

```
# Metrics
kong_request_status_count{api="compositeSearch",status_code="200"} 328
kong_latency_time{api="compositeSearch"}	38
...
```

* Prometheus periodically scrapes metrics from statsd exporter