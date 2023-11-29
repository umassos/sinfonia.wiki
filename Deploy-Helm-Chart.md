# Deploy Helm Chart

## Quick explainer

Helm Chart is a framework to streamline the deployment of Kubernetes applications (think Dockerfile for Docker).

## Prerequisite

### Install Helm binary

Follow link https://helm.sh/docs/intro/install/ to install Helm.

tl;dr:

MacOS: 
```
brew install helm
```

Debian/Ubuntu: 
```
curl https://baltocdn.com/helm/signing.asc | gpg --dearmor | sudo tee /usr/share/keyrings/helm.gpg > /dev/null
sudo apt-get install apt-transport-https --yes
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/helm.gpg] https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt-get update
sudo apt-get install helm
```

Windows (Chocolatey):
```
choco install kubernetes-helm
```

Windows (Scoop):
```
scoop install helm
```

Verify that Helm is installed:
```
helm version
```

## Deploy Helm Chart

Sinfonia provides default Helm charts for testing, data visualization, and tier deployments. The following tutorial relates to the *helloworld* chart, but the steps applies for any Helm charts.

The Sinfonia codebase provides Helm Charts in the folder charts/

1. Spin up Helm chart: 
``` 
helm install [chart name] charts/helloworld
```

After this command, Helm will run the scripts to launch the *helloworld* app, which is a Django backend. To check that the app is launched, run the following command,
```
kubectl get pods -o wide
```

1. Forward Kubernetes port to host machine

In a production environment, Kubernetes pods talk to each other via Wireguard (?) or HTTP requests. However, one can interact with a pod via port forwarding to host machine.

Get Pod name (replace [app name] with helloworld):
```
export POD_NAME=$(kubectl get pods --namespace default -l "app.kubernetes.io/name=[app name],app.kubernetes.io/instance=[app name]" -o jsonpath="{.items[0].metadata.name}")
```

Get Pod internal port:
```
export CONTAINER_PORT=$(kubectl get pod --namespace default $POD_NAME -o jsonpath="{.spec.containers[0].ports[0].containerPort}")
```

(Trick: echo (print) out these env vars to see what is happening)

Forward port to host machine. Here, we are connecting localhost:8080 (replace as needed) to the pod internal service:
```
kubectl --namespace default port-forward $POD_NAME 8080:$CONTAINER_PORT
```

The previous command launches a daemon to listen to requests to localhost:8080 and transfer them to the Pod internal service. This will freeze up the CLI. A trick is to run this command in the background as follows:
```
kubectl --namespace default port-forward $POD_NAME 8080:$CONTAINER_PORT &
```

The provided Sinfonia Helm charts communicate via WebSocket so one cannot simply uses curl requests. One way to interact with the WebSocket service is to write a WebSocket client script:

## Uninstall Helm chart

To down a Helm chart, first acquire the chart name with the following command:
```
helm list
```

After the chart name is acquired, run the following command to uninstall it:
```
helm uninstall [chart name]
```