# Kubernetes lab notes

I ran the log processing app on a small Kubernetes cluster and broke it in different ways to learn how to find the cause.
This is a learning lab, not a production setup.

## Setup

- AWS EC2 (Tokyo), Ubuntu 24.04
- Kubernetes v1.36.4, one node, installed with kubeadm
- containerd 2.2.1, Flannel
- Deployment `web-deploy` with 3 replicas, Service `web-service`
- Image built with Podman, exported as a tar file and imported into containerd

```text
Traffic:  client -> Service:80 -> Pod:8000 -> app
Probes:   kubelet -> Pod:8000/health
```

## Failures I worked through

### 1. Probes still pointed to nginx

- **What I did:** changed the Deployment image from nginx to my Python app.
- **Problem:** the readiness and liveness probes still used the old nginx port and path.
- **Fix:** changed the probes to port `8000` and path `/health`. The Pods became healthy.

### 2. Pods stuck in Pending

- **What I did:** set the CPU request to `1500m` per Pod.
- **What I saw:** `FailedScheduling: Insufficient cpu`.
- **Fix:** lowered the request to `300m`. All 3 replicas were available again.
- **Learned:** this fails before the image is pulled, so container logs cannot help here.

### 3. OOMKilled

- **What I did:** set a `10Mi` memory limit on a separate test Deployment.
- **What I saw:** `OOMKilled`, exit code `137`, 6 restarts, BackOff events.
- **Fix:** raised the limit to `128Mi`. The new Pod was `1/1 Running` with 0 restarts.

### 4. Failed rollout

- **What I did:** rolled out an image tag for testing, `v999`.
- **What I saw:** I was testing a bad image, but the new Pod never got that far. It could not be scheduled because the node had no CPU left, and the rollout passed its deadline.
- **Fix:** `kubectl rollout undo deployment/web-deploy`.
- **Learned:** look at the first step that failed, not the one you expected to fail.

### 5. Wrong Service targetPort

- **Problem:** the app listened on `8000`, but the Service still sent traffic to port `80` from the nginx setup.
- **Fix:** changed `targetPort` to `8000`.
- **Missing:** I have no saved `curl` result from after this change.

## Other things I tried

- Stopped kubelet: the node became NotReady, but containerd kept running
- Deleted a Pod: the ReplicaSet created a new one
- Changed Pod labels: saw the effect on Service endpoints and the ReplicaSet
- Used namespaces, and passed ConfigMap and Secret values as environment variables

## Practice scenarios (not run on a cluster)

I also worked through two incidents as written exercises. The outputs were simulated.

1. A Service that sometimes timed out because one of three Pods was unreachable
2. Three Pods in different states: one OK, one returning 500 on `/report`, one timing out

In both, I compared the Pods one by one, kept the evidence, replaced only the bad Pods and checked the Service again.

## What is missing

These notes were written after the labs. I did not keep all the raw output, and the Dockerfile and manifests are not in this repo. The app code may also have changed since the image was built.
