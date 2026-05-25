
# Podman WebPod Project

This is a Podman-native container project using pods and Kubernetes YAML export.

## Features
- Pod-based architecture (webpod)
- Nginx web server container
- Debug Alpine container
- Shared pod networking
- Kubernetes YAML generated using Podman

## one command to Run Project

```bash
podman play kube webpod.yaml

## one command to stop projec
```bash
podman play kube --down webpod.yaml

Access

http://localhost:8080

Tech
Podman (rootless containers)
Pods
Kubernetes YAML export (Podman generate kube)
---
