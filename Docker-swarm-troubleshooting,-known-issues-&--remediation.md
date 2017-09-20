### 1: Service not starting or gets killed often

Run the below command in docker swarm master to find cause of the issue

```
docker service ps <service-name> --no-trunc
```

If you don't see any error above, you can check the logs of the service using below command

```
docker service logs <service-name> --tail 200
```

#### Know Issue 1.1: Starting container failed: Address already in use

* *Docker swarm issue:* https://github.com/moby/moby/issues/34163
* *Remediation*:
  * SSH into docker swarm agent where this error is reported
  * Restart docker service using `sudo service docker restart`

#### Know Issue 2.1: Exited (137)

The exit code 137(128+9) is due to KILL signal 9. This happens when the container gets killed by `SIGKILL (9)`. This can happen when container gets killed due to OutOfMemory Error.

* *Docker swarm issue:* https://github.com/moby/moby/issues/21083#issuecomment-239578836
* *Remediation*:
  * Confirm if it is due to memory by looking into memory usage metrics for this service container in grafana dashboard
  * If it is memory issue, increase the value of `reservation_memory` and `limit_memory` for this service and deployment variables
  ```
  resources:
    reservations:
      memory: <new_value_for_reservation_memory>
    limits:
      memory: <new_value_for_limit_memory>
  ```
  * Ensure your application heap size around 1/3rd or 1/2 of the memory reserved. Applications would need memory other heap memory for metadata and other resources



