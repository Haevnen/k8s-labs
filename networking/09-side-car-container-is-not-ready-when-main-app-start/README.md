# Sidecar container is not ready when main container start

## Problem
- There is a pod called `sleepy` in the `challenge` namespace
- There are 2 containers running inside the `sleepy` pod, one of them is native sidecar container (with `restartPolicy: Always`) that _continue alongside the application after initialization_
- But after starting the sidecar container, the main container started and made a request to sidecar that got 503 error -> this make the main container treated this as an error and exited with code 1
- After the main application container had terminated, k8s stopped the native sidecar

```shell
laborant@kube-01:~$ k logs sleepy -c sleepy-sidecar -n challenge
Starting sleepy sidecar...
 * Serving Flask app 'sleepy-sidecar'
 * Debug mode: off
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on http://127.0.0.1:4567
Press CTRL+C to quit
127.0.0.1 - - [01/Dec/2026 14:14:25] "GET /identity HTTP/1.1" 503 -
laborant@kube-01:~$ k logs sleepy -c app -n challenge
Starting app...
Requesting identity...
An error occurred: 503 Server Error: SERVICE UNAVAILABLE for url: http://localhost:4567/identity
```

```shell
Events:
  Type    Reason     Age    From               Message
  ----    ------     ----   ----               -------
  Normal  Scheduled  7m36s  default-scheduler  Successfully assigned challenge/sleepy to kube-01
  Normal  Pulled     7m36s  kubelet            spec.initContainers{sleepy-sidecar}: Container image "ghcr.io/iximiuz/labs/kubernetes-native-sidecars/sleepy-sidecar:v1.0.0" already present on machine and can be accessed by the pod
  Normal  Created    7m36s  kubelet            spec.initContainers{sleepy-sidecar}: Container created
  Normal  Started    7m36s  kubelet            spec.initContainers{sleepy-sidecar}: Container started
  Normal  Pulled     7m36s  kubelet            spec.containers{app}: Container image "ghcr.io/iximiuz/labs/kubernetes-native-sidecars/app:v1.0.0" already present on machine and can be accessed by the pod
  Normal  Created    7m36s  kubelet            spec.containers{app}: Container created
  Normal  Started    7m36s  kubelet            spec.containers{app}: Container started
  Normal  Killing    7m35s  kubelet            spec.initContainers{sleepy-sidecar}: Stopping container sleepy-sidecar
```

## Solution
- Find a way to check native sidecar working status before starting the main container.
  + `startupProbe` : verify if the application within a container is started. If the startup probe fails, the kubelet kills the container.
  + `livenessProve` : determine when to restart a container (e.g., catch a deadlock and restart the container)
  + `readinessProbe` : determine when a container is ready to accept traffic

> With this problem, the `readinessProbe` can marks the Pod as not ready until the sidecar is ready, but the main container can still start. 
> And it does NOT prevent another container in the same Pod from starting/making requests (**ONLY THROUGH K8S SERVICE**)

- With `startupProbe` + native sidecar, which wait for the check to pass before K8s starts the next container in the Pod
  + There are several check mechanisms 
    - `exec` : execute a command inside a container
    - `httpGet` : perform HTTP request against Pod's IP address on a specific PATH/PORT
    - `grpc` : perform gRPC call
    - `tcpSocket` : open a socket in target container. If the container closes the connection immediately after it opens -> healthy

> The sidecar container only listen on `http://127.0.0.1:4567` so httpGet at Pod's IP address is not suitable -> go to `exec` options

  ```shell
  startupProbe:
    exec:
      command:
        - sh
        - -c
        - '[["$(curl -s localhost:4567/healthz)" =~ "OK"]]'
      failureThreshold: 999 # allow failed up to 999 times 
      periodSeconds: 2 # check every 2 seconds
  ```

  ![alt text](image.png)