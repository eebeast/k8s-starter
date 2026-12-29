# Kubernetes manifest practice

This folder contains small YAML examples for creating Kubernetes Pods, controllers, a Deployment, and a Service.

## Files

| File | Kubernetes resource | What it demonstrates |
| --- | --- | --- |
| `pod-defination.yml` | Pod | A Pod labeled `app: myapp` and `type: firstPod`. |
| `pod-practice.yml` | Pod | A separate NGINX Pod labeled `app: nginx` and `tier: backend`. |
| `rc-defination.yml` | ReplicationController | Keeps three matching NGINX Pods running. |
| `rs-defination.yml` | ReplicaSet | Keeps five Pods matching its selector running. |
| `deployment.yml` | Deployment | Manages three Pods through a ReplicaSet. |
| `service-defination.yml` | NodePort Service | Routes port 80 traffic to Pods labeled `app: myapp`; exposes node port `30008`. |

The `*-defination.yml` filenames use the spelling already present in this folder.

## Concepts

| Concept | Definition |
| --- | --- |
| `apiVersion` | Kubernetes API version used to interpret the manifest. |
| `kind` | Type of resource described, such as `Pod` or `Deployment`. |
| `metadata` | Resource identity and labels. Labels are key/value tags used for grouping and selection. |
| `spec` | The desired configuration for the resource. |
| Pod | The smallest deployable unit in Kubernetes; it runs one or more containers together. |
| ReplicationController | Keeps a configured number of matching Pods running. |
| ReplicaSet | Keeps a configured number of Pods matching its label selector running. |
| Deployment | Manages ReplicaSets and supports declarative updates to Pods. |
| Service | Gives a stable network endpoint to a set of Pods selected by labels. |
| NodePort | A Service type that also exposes the Service on a port of each cluster node. |

## Apply a manifest

With `kubectl` configured to use a Kubernetes cluster, apply one resource at a time:

```sh
kubectl apply -f deployment.yml
kubectl get deployments,pods
```

Replace `deployment.yml` with another filename from the table to apply a different example. The Service selects Pods with `app: myapp`; the practice Pod uses `app: nginx` and is not selected by it.

## Project map

| Path | Purpose |
|---|---|
| `deployment.yml` | Configuration or deployment manifest |
| `pod-defination.yml` | Configuration or deployment manifest |
| `pod-practice.yml` | Configuration or deployment manifest |
| `rc-defination.yml` | Configuration or deployment manifest |
| `rs-defination.yml` | Configuration or deployment manifest |
| `service-defination.yml` | Configuration or deployment manifest |
