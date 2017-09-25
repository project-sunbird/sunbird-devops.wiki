Grafana dashboards are saved in [grafana-dashboards](https://github.com/project-sunbird/grafana-dashboards) repo

### Editing dashboards

Edit the dashboard in `dev` environment and verify the dashboard. If results are as expected, save the dashboard. 

### Export dasboards

Dashboards saved in `dev` environment are pushed to the [grafana-dashboards](https://github.com/project-sunbird/grafana-dashboards) repo daily using scheduled jenkins job `Dev/Grafana_Dashboards_Export`

### Import dashboards

You can import grafana dashboards [grafana-dashboards](https://github.com/project-sunbird/grafana-dashboards) repo from to grafana using `Grafana_Dashboards_Import` jenkins job. This job uses the `ansible/roles/grafana-dashboard-import`. 

> NOTE: This will overwrite all the dashboards provided by sunbird. If you have custom graphs, please keep them in separate dashboard to ensure it doesn't get overwritten during import

The asnible role internally uses [wizzy](https://utkarshcmu.github.io/wizzy-site/home/) to achieve this. If you are not familiar with ansible, you can use wizzy directly