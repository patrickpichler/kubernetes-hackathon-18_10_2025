# What is this repo?
This repo contains a small silly example that was used as part of a small Kubernetes focused workshop.

# Install Kubernetes locally
## Install kind

[Docs](https://kind.sigs.k8s.io/docs/user/quick-start/)

### On Linux
```sh
# For AMD64 / x86_64
[ $(uname -m) = x86_64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.30.0/kind-linux-amd64
# For ARM64
[ $(uname -m) = aarch64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.30.0/kind-linux-arm64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
```

### On Mac (with Brew)

You need Docker installed either through the likes of Docker Desktop, [lima-vm](https://lima-vm.io/), or [Orbstack](https://orbstack.dev/).

```sh
brew install kind
```

## Create kind cluster
```sh
kind create cluster --config cluster.yaml
```

Note that the `cluster.yaml` will forward the local `30001` port to the node.

## Alternative: use k3s/k0s

Lightweight Kubernetes distributions, that is easy to install and runs directly on the host. On MacOS, you need to install it
within a VM (I can recommend either [lima-vm](https://lima-vm.io/), or [Orbstack](https://orbstack.dev/)).

[k3s](https://k3s.io/)
[k0s](https://k0sproject.io/)

# Install kubectl

`kubectl` is a tool to talk to the Kubernetes Cluster from the command line.

See [docs](https://kubernetes.io/docs/tasks/tools/#kubectl) on how to install it for your system.

## UI Tools
* https://headlamp.dev/
* https://github.com/MuhammedKalkan/OpenLens
* https://k9scli.io/ (TUI)

# Deploy resource

```sh
kubectl apply -f configmap.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```
