# Alerts

### `service_flapping`

This alert indicates the service status has been flapping between up down for specified time

**Troubleshooting**

* Open `Availability` dashboard in grafana
* Select the time range between which alert was generated
* Select the url interested in all the graphs in this dashboard
* "Availability" graph shows up(value 1) and down(value 0) status for the url
* "Probe Time" graph shows the time taken for accessing url
* "Probe Status Code" shows the HTTP status code for the url. Status code `0` is returned when a url is unreachable or connection timed out after `5` seconds (configured time out value for urls)

