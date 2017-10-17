[Blackbox exporter](https://github.com/prometheus/blackbox_exporter) is for monitoring API and TCP endpoints. Please checkout examples of [blackbox exporter modules](https://github.com/prometheus/blackbox_exporter/blob/master/example.yml)

Sunbird's blackbox_exporter modules are defined in [`blackboxconfig.yml`](https://github.com/project-sunbird/sunbird-devops/blob/e7055bf84e11d33b138e17b8fe4aaf8173f02fc3/ansible/roles/stack-monitor/templates/blackboxconfig.yml#L1)

### Monitoring APIs

APIs are monitored using `http` modules

Example:

```yml
# prometheus.yml
- job_name: 'availability_static_site'
  metrics_path: /probe
  params:
    module: [http_2xx]  # Look for a HTTP 200 response.
  static_configs:
  - targets:
    - {{static_site_url}}
  relabel_configs:
    - source_labels: [__address__]
      target_label: __param_target
    - source_labels: [__param_target]
      target_label: instance
    - target_label: __address__
      replacement: monitor_blackbox-exporter:9115  # Blackbox exporter.
```

Please read [relabel_configs](https://prometheus.io/docs/operating/configuration/#<relabel_config>) to understand relabelling. The `relabel_configs` used by blackbox exporter is not documented well. We are following the structure provided in [example config](https://github.com/prometheus/blackbox_exporter#prometheus-configuration)

### Monitoring TCP end points

APIs are monitored using `tcp` module

Example:

```yml
# prometheus.yml
- job_name: 'availability_cassandra'
  metrics_path: /probe
  params:
    module: [tcp_connect]
  static_configs:
  - targets:
    - {{ cassandra_host }}:{{ cassandra_port }}
  relabel_configs:
    - source_labels: [__address__]
      target_label: __param_target
    - source_labels: [__param_target]
      target_label: instance
    - target_label: __address__
      replacement: monitor_blackbox-exporter:9115  # Blackbox exporter.
```

Please read [relabel_configs](https://prometheus.io/docs/operating/configuration/#<relabel_config>) to understand relabelling. The `relabel_configs` used by blackbox exporter is not documented well. We are following the structure provided in [example config](https://github.com/prometheus/blackbox_exporter#prometheus-configuration)
