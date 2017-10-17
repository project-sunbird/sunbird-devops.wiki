* The alerts are configured in a way to ensure teams get alert notifications for services they own
* This is achieved using [`route`](https://prometheus.io/docs/alerting/configuration/#route) feature provided by alert manager

This is achieved by attaching `owner` label to the metrics by configuring scrape jobs in `prometheus.yml`. Example

```yml
# prometheus.yml
- job_name: 'availability_static_site'
  ...    
  labels:
    "owner": "site_team"

- job_name: 'availability_cassandra'
  ...    
  labels:
    "owner": "app_team"
```


Routes are configured as

```yml
# alertmanagerconfig.yml
route:
  receiver: 'devops_team' # default receiver when route defined below is matched
  routes:
  - receiver: slack # always send alerts to slack channel
    continue: true
  - match:
      owner: app_team
    receiver: app_team
  - match:
      owner: site_team
    receiver: site_team
...
```

Alert receivers are defined as

```yml
# alertmanagerconfig.yml
receivers:
  - name: 'devops_team'
    email_configs:
        to: '{{ devops_alerts_mailing_list }}'

  - name: 'app_team'
    email_configs:
        to: '{{ app_alerts_mailing_list }}'

  - name: 'site_team'
    email_configs:
        to: '{{ site_alerts_mailing_list }}'
```

The email ids receiving alerts are defines by ansible variables

```yml
devops_alerts_mailing_list: 'foo@bar.com, qux@baz.com'
app_alerts_mailing_list: 
site_alerts_mailing_list: 
```