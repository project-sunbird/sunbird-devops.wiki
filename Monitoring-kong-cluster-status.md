## Overview

[[ images/Sunbird kong cluster status metrics monitoring.png ]]

Image: [Edit link](https://docs.google.com/drawings/d/1uaoyWxdWkVXbpUiWkuWJlLyA45i5jaX1Q68s85e9FAg/edit)

## Process

* Kong [cluster status API](https://getkong.org/docs/0.9.x/admin-api/#retrieve-cluster-status) returns response

```json
{
  "data": [
    {
      "address": "x.x.x.15:7946",
      "status": "failed"
    },
    {
      "address": "x.x.x.19:7946",
      "status": "alive"
    },
    {
      "address": "x.x.x.12:7946",
      "status": "alive"
    }
  ],
  "total": 3
}
```

* [Jsonpath exporter](https://github.com/project-sunbird/prometheus-jsonpath-exporter) is configured as

```yml
json_data_url: http://kong:8001/cluster
metric_name_prefix: kong_cluster # All metric names will be prefixed with this value
metrics:
- name: total_nodes # Final metric name will be kong_cluster_total_nodes
  description: Total number of nodes in kong cluster
  path: $.total
- name: alive_nodes # Final metric name will be kong_cluster_alive_nodes
  description: Number of live nodes in kong cluster
  path: count($.data[@.status is "alive"])
```

will expose metrics as

```
kong_cluster_total_nodes 3.0
kong_cluster_alive_nodes 2.0
```